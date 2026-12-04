# RH850 Classical CAN Custom Transfer

[繁體中文](README.zh-TW.md) | [English](README.md)

R7F701684（RH850／F1KM-S1）的 standalone、非破壞性通訊測試。PC workflow 為 **Custom Transfer**。各啟用 bus 擁有獨立 protocol context、statistics 與 duplicate-response cache，不使用 App BIN、metadata、Flash erase 或 Flash write。

## 板級與通訊設定

| 項目 | 設定 |
| --- | --- |
| MCU | R7F701684，100 pins、1 MiB Code Flash |
| Clock | X1 16 MHz，CPU 120 MHz，CAN communication clock 40 MHz |
| Connector | CN6／CN8，MCU CAN1／CAN4 |
| CAN pins | CAN1 P10_7／P10_6 Alt4，CAN4 P0_10／P0_9 Alt5 |
| Transceiver | EVM CAN／CAN-FD transceivers，見 board manuals |
| CAN mode／rate | Classical CAN，500 kbit/s |
| Request／response | Standard data IDs 0x710／0x711，DLC8 |
| RX rule | Exact 0x710／0x7FF，僅 data frames |
| RX 執行 | FIFO1／4 共用 EIINT23，各 port 16-slot SPSC queue、15 usable |
| 診斷 | UART0 TX P0_2、115200 bit/s，選用 logic-level output |
| RAM | LRAM FEDE0000..FEDF7FFF、retention RAM FEDF8000..FEDFFFFF |

- CAN 介面使用外部 transceiver 並共用 signal ground，測試 bus 的兩個實體端點須確認終端電阻。
- UART 為選用、有界、polled 診斷輸出，UART CPU interrupts 保持 masked。
- 使用相容邏輯電位的 adapter，不使用 RS-232 電壓介面。

## EVM ports 與 buffer 配置

- EVM target 為 R7F701684（100 pins、1 MiB Code Flash），X1=16 MHz。預設啟用 MCU CAN1 與 CAN4。
- 在 `can_port_config.h` 將各 ENABLE_PORT_CAN0..5 flag 設為 0 或 1，至少一個須為 1。每個工程擁有本地 `can_port_config.h`。
- 同時安裝的 Boot／App 須使用相容 port 與 communication settings。

| MCU port | TX／RX routing | EVM connector |
| --- | --- | --- |
| CAN1 | P10_7 Alt4／P10_6 Alt4 | Board CAN0、CN6 |
| CAN4 | P0_10 Alt5／P0_9 Alt5 | Board CAN1、CN8 |

- Board connector 標籤不等於 MCU channel 編號。
- BLDC V2：S7_6／5 ON，S7_4／2 ON，S7_3／1 OFF。
- ASK V3：J20 1-2／3-4 對應 CAN1，5-6／7-8 對應 CAN4。
- 終端電阻依 board manual 的 S4 設定。獨立 buses 維持 S4_3／4 OFF。
- 一次只將受測 bus 接到 host，再對另一 bus 重複測試。Tool bridge-port selector 選的是 Host port，不是 Device port。

- 每個啟用 MCU channel 擁有 RX FIFO[channel] 與 16-slot RAM queue（15 usable），counter 獨立，reply 送回來源 channel。
- TX 使用各 channel 的 buffer0，status index 為 channel*32。不使用 RX Message Buffers 或 common TX／RX FIFOs。
- FD RX allocation 含硬體 message headers，每 port 1216 bytes。預設兩 ports 為 2432 bytes，全部六 ports 為 7296 bytes，未超過 21504-byte 共用 RX／FIFO budget（hardware manual 24.10.1.5）。Classical 每 port 使用 320 bytes。
- CPU RAM queues 與 CAN message RAM 分開。停用 ports 不配置 queues 或 active filters。
- CAN0／2／3／5 需要板級 routing 及相容的外部 transceivers。

- [BLDC V2 手冊](https://www.renesas.com/en/document/mat/rh850f1km-s1-bldc-starter-kit-v2-users-manual)
- [ASK V3 手冊](https://www.renesas.com/en/document/mat/rh850f1km-s1-starter-kit-v3-user-manual-hardware)

## 建置與產物

以 CS+ 與 CC-RH 開啟此工程的 `.mtpj`，執行 **Build / Rebuild**。既有工程建置 hooks 會自動執行。

<details><summary>選用命令列建置</summary>

在 CS+ CC 開啟 `Sample_Project_RH850_S1_CAN_Transfer.mtpj`，以 CC-RH V2.07.00 Rebuild。所選 Device 為 R7F701684。

燒錄器映像為：

`DefaultBuild/Sample_Project_RH850_S1_CAN_Transfer.mot`

此映像從位址零開始，包含 standalone runtime，不是 Boot-only 映像，也不是 Tool CAN Upgrade BIN。

配套 `simple_renesas_isp_tool` checkout 也提供選用的 PowerShell 入口：

```powershell
.\scripts\build_rh850_can_transfer.ps1 -DeviceProject ..\Sample_Project_RH850_S1_CAN_Transfer -Prepare
.\scripts\test_rh850_transfer.ps1 -DeviceProject ..\Sample_Project_RH850_S1_CAN_Transfer
```

</details>

- `-DeviceProject` 為此 checkout 的相對或絕對位置。
- `-Prepare` 只核對受管理的 source registrations 與 generated vector projection，保留 SC sources，並在 Tool tmp 備份 MTPJ。SC 重新產生後執行此入口。
- 此流程從建置排除複製的 demo runtime 與 per-slot dummy ISR source，不刪除原檔。
- 韌體建置不需要 Python runtime。Native model tests 另使用既有 Visual Studio C／C++ developer tools。

本地 CS+ post-build hook `tools/verify_transfer.ps1` 檢查實際 MOT／map、全部 512 vector destinations，以及 debugger reservation 以下的 RAM／stack。Hook 隨此 standalone 工程提供，一般 Rebuild 不需要 Tool checkout。

## 來源碼導覽

| 檔案 | 職責 |
| --- | --- |
| `can_transfer_config.h` | IDs、target 0x8501、diagnostic trace 選項 |
| `can_transfer_protocol.c/.h` | 可攜式 C90 command decoding、CRC8、duplicate cache 與 counters |
| `rh850_can.c/.h` | 共用 multi-port IRQ／queue／TX core 上的 Classical wrapper |
| `custom_func.c` | Main-loop protocol dispatch、UART trace 與 OSTM0 tick |
| `hal/can/can_service.c/.h`、`rs_canfd*` | 共用 v4 queues、TX events、validation 與 register driver |
| `hal/can/can_config.c`、`hal/can/can_board.c` | Exact protocol filters 與 EVM 684／16 MHz pin／clock／INTC adapter |
| `generated_projection/device_vectors.c` | 完整 512-entry INTBP table，未用 entries 共用單一 handler |
| `boot.asm`／`cstart.asm` | Reset、ECC RAM 初始化、INTBP 與 C runtime |

- 僅 RX interrupt 消費 hardware FIFO。Main loop 消費 RAM，執行 protocol decoding、logging 與 TX。
- Queue 滿時丟棄最新 frame 並增加 diagnostics。ISR 每次最多 drain 16 frames，滿批時再要求 interrupt，因此接收沒有 polling fallback。
- Standalone table 將 CAN RX 對應 channel 23，1-ms OSTM0 tick 對應 84。

- Service／driver 與 standalone MultiCHv4 core 相同，工程仍保留自己的 EVM settings 與 Custom Transfer protocol。不引入 demo console／accept-all rules 或 v4 startup／vector table。
- TX 必須收到相符 DONE event 才算成功，enqueue 不代表完成。Timeout 只要求一次 abort，結果未確認時鎖住該 bus 的 TX fault，不自動 restart／replay。
- Channel stop／recover 與 tag cancellation 是 foreground C APIs，不是新 Tool commands。明確控制前須先結束 protocol transaction 並保存 diagnostics。
- 其他 channels 及 queues 各自獨立。Hardware error flags 保留，不由背景 status reads 或 CLEAR_STATS 清除。

## Tool 操作

1. 以 debugger／programmer 安裝 standalone MOT。
2. CANH、CANL 與 signal ground 連接至 MCU CAN host。
3. Tool 使用 `Open + Probe Host`，選 bridge CAN port，再選 Classical CAN／500K／Custom Transfer。
4. 選 `Discover Test Target`，確認 target 0x8501 與 label `R7F70168`。
5. 選 `Transfer Test`，若使用 Device UART TRACE，與 Tool log 比對。

Custom Transfer v1 使用八字元 label。`R7F70168` 是短 label，不是完整 MCU part number，完整料號見 board table。

| Statistic | 意義 |
| --- | --- |
| 0／1 | Protocol requests／成功完成的 transmissions |
| 2 | Clear 後觀察到的 hardware-lost events 加 software queue drops |
| 3 | TX failures |
| 4／5／6 | 含 invalid frames 的 protocol errors／CRC errors／duplicates |
| 7／8／9 | Main loop 觀察到進入 warning／passive／bus-off 的 transitions |
| 10 | 最近 initialization／TX outcome，值依 `rs_canfd_result_t`。RX lost／invalid observations 另行回報 |
| 11 | 所選 MCU channel ERFL 的低 16 bits，依 RH850 hardware manual 解碼 |

- Counters 在 65535 saturation。GET_STATS 為 read-only，CLEAR_STATS 只重設 protocol counters，不 reset CAN 或清除 peripheral error flags。
- Lost-event counter 不代表硬體每個遺失 frame 的精確次數。Polling error-state transitions 無法擷取短於一次 loop 間隔的狀態。

## 驗證與參考資料

提供離線 CC-RH rebuild、實際 MOT／vector guards、C90 protocol／production PC client tests 與實際 IRQ／queue adapter models。Models 模擬 peripheral／API 邊界，不能作為實體 CAN timing、transceiver operation 或 hardware interrupt acceptance 的證據。

- [Tool 操作與共用協定](https://released.github.io/slide_simple_renesas_isp_tool/#custom-transfer)
- [Custom Transfer byte 格式](https://github.com/released/simple_renesas_isp_tool/blob/main/docs/F13_TRANSFER_PROTOCOL.md)
- [EVM 硬體](https://www.renesas.com/en/document/mat/rh850f1km-s1-starter-kit-v3-user-manual-hardware)
- [RH850／F1KM hardware manual](https://www.renesas.com/en/document/mah/rh850f1km-rh850f1kh-users-manual-hardware)

## 工程入口

- `custom_func.c` 提供 `hardware_init()` 初始化與 `loop()` 前景服務。應用程式的初始化與前景工作放在這些 callback，保留既有通訊 service 呼叫。
- 所選的 main／startup adapter 管理入口與交接。
- 產生的周邊原始檔留在 `src/`。使用 Code Generator 或 Smart Configurator 後，保留 MTPJ 的來源檔選擇，再重建檢查映像與向量。

## 專案配置與獨立建置

此專案包含自己的來源碼、設定 header 與建置工具，不需要相鄰的 Boot、App 或 Transfer checkout 才能編譯。資料夾名稱須與 `.mtpj` 檔名相符，必要時移除 ZIP 下載附加的尾碼。可在 CS+ 執行 Rebuild，或使用以下本地 PowerShell 入口：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

| 位置 | 責任 |
| --- | --- |
| `custom_func.c` | `hardware_init()` 初始化、`loop()` 週期工作與 runtime orchestration |
| `hal/can` | 此專案使用的 CAN service、controller driver 與 adapter |
| `hal/device` | Device、clock、peripheral 與 CPU handoff APIs |
| `hal/image` | Metadata parser／profile、映像驗證與軟體 CRC |
| `hal/flash` | 所選映像需要的 Flash 存取與 geometry APIs |
| `hal/isp` | Update／Transfer protocol 與 transport APIs |
| 根目錄設定 header | 本地 MCU／Flash、handoff 與通訊契約 |
| `tools` 與根目錄 PowerShell helpers | 本地 metadata／IRQ 產生與已連結映像檢查 |
| `src` | Code Generator 或 Smart Configurator 周邊原始碼 |

- 只有目前 CS+ 專案設定註冊的原始檔會參與連結。
- 產生的 main／vector 實作不得成為第二個有效入口。
- 程式碼產生後，保留 `custom_func.c` callbacks 與所選 startup adapter。

- Boot 與 App 各自持有本地契約。安裝配對映像時，MCU、Flash layout、image format、IRQ ABI、handoff 與通訊設定須相容。
- App release 在 App 專案的 `app_image_config.h` 與 `app_irq_handlers.h` 編輯。重建所選 App 後，重新產生 metadata、vectors、update BIN 與 timing BINs。
- App-only 建置不需要 Boot sources，也不改寫 Boot。選用的合併映像封裝可在 validated Boot artifacts 存在時讀取它們。

## 診斷文字輸出

工程本地 `retarget_config.h` 在編譯時選擇 formatter：

```c
#define TINY_PRINTF_FULL 1 /* 1: Full C99-format mode; 0: Current mode. */
```

- Mode 變更後須 Rebuild。Full 為預設，支援 C99 integer、string／character、pointer、`f/F/e/E/g/G/a/A`、`n`、`hh/h/l/ll/j/z/t/L`、flags、numeric／dynamic width 與 precision。
- Current 保留既有 format subset、finite rounding 與 attempted-character counts。
- 兩者均保留 streamed precision 與工程有界的 UART0 等待，ISP data 使用獨立介面。

```c
#include "retarget.h"
/* Foreground, after UART0 initialization. Use types matching each format. */
tiny_printf("counter=%lu status=0x%08lX\r\n", counter, status);
tiny_printf("voltage=%*.*f size=%zu\r\n", 12, 3, voltage, size);
```

- Full 使用固定 C locale 與 nearest／ties-to-even rounding。精確十進位轉換不呼叫 vendor `printf`。
- Double／long-double precision 依所選 CC-RH `-Xdbl_size` 設定，兩種類型須相同。多印小數位不會增加 floating-point precision。
- `%lc`／`%ls` 接受 C-locale ASCII wide characters，無法表示的字元回傳負值。一般 `%s` 複製 encoded bytes。
- `%p` 使用 hexadecimal `0x...`，null 為 `0x0`。C standard 將 pointer notation 定義為 implementation-defined。

- Full 回傳 UART 接受的字元數，format／count／encoding error 或 UART timeout 則回傳負值。這不代表 receiver／wire acknowledgement。
- `SendChar()` 在既有等待上限內回傳接受的 unsigned byte 或 -1。Current mode 忽略 hook error，保留 attempted-output count。
- Formatting 在 foreground 執行，不在 ISR 或 Flash P／E 路徑執行。

Format 範例與 mode table 見 [RH850 Log 指南](https://released.github.io/slide_boot_loader_for_RH850/app-development.html#rh850-runtime-log)。

## UART0 本機 reset

- 診斷 UART0 使用 115200、8-N-1。Terminal TX 接 Device UART0 RX，兩端共地。
- 傳送 `z` 或 `Z`，由前景迴圈要求一般 MCU reset。
- App 重啟沿用既有 Boot／App 驗證流程。Tool Enter Boot 仍為獨立的更新模式操作。

## 角色與啟動流程

- 角色：Transfer。
- [RH850／CAN Boot／App 流程與平台差異](https://released.github.io/slide_boot_loader_for_RH850/architecture.html#boot-flow-rh850-can)。
- Transfer 使用自己的 programmer HEX，不進入 Flash 更新路徑。
- Boot 與 App 維持配對的映像及 IRQ 契約。
