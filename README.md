[README.md](https://github.com/user-attachments/files/36286835/README.md)
# ⚡ F1NTY Optimizer

Оптимизатор Windows 10 с GUI (Python/Tkinter): отключение телеметрии и лишних
служб в один клик, с полным выборочным откатом. RU/EN, встроенная иконка,
готовый exe.

## Возможности

- **Блок С — 53 службы в disabled**: телеметрия, отчёты об ошибках,
  Xbox, удалённый доступ, учётные записи Microsoft, per-user шаблоны,
  легаси (факс, кошелёк, RetailDemo, смарт-карты, родительский контроль)
- **Блок Р — 26 служб в manual (demand)**: диагностика, теневые копии,
  сетевые службы — не работают в фоне, запускаются только при необходимости
- **Телеметрия**: CEIP, WER, Cortana, реклама, Delivery Optimization,
  «рекомендуемый» контент, News and Interests, Copilot, 17 задач планировщика,
  очистка ETL-логов
- **Драйверы**: запрет ТОЛЬКО автоскачивания драйверов через Windows Update
  (отдельный пункт, с отдельным откатом)
- **Фон**: OneDrive (процесс, автозапуск, задачи планировщика) и Edge
  (Startup Boost, фоновый режим) убираются политиками — переживают ребут
- **Память**: склейка svchost (SvcHostSplitThresholdInKB = 8 ГБ) —
  заметно меньше процессов svchost и расхода ОЗУ в простое
- **Тюнинг**: GameDVR off, Win32PrioritySeparation 38, SystemResponsiveness 10,
  NetworkThrottlingIndex 0xFFFFFFFF, снятие Startup-задержки
- **Откаты R1–R6**: каждый блок возвращается отдельно, есть полный откат

## Чего НЕ трогает

- **Windows Update**: wuauserv, UsoSvc, BITS, DoSvc, WaaSMedicSvc, wisvc —
  не тронуты, обновления работают как обычно
- **Defender**: облачная защита (MAPS/Spynet) и защита в реальном времени —
  работают; отключена только сетевая инспекция (NIS)
- **Spooler** (очередь печати), **Bluetooth**, **Wi-Fi (WlanSvc)**,
  **индексация поиска (WSearch)** — не тронуты
- **Hyper-V** (HvHost, vmic*) — не тронуты, VM и WSL2 работают
- Установленные драйверы — не тронуты, блокируется только автоскачивание новых

## Что конкретно отключается

<details>
<summary>Блок С — 53 службы (disabled)</summary>

| Группа | Службы |
|---|---|
| Телеметрия | DiagTrack, IEEtwCollectorService, WerSvc, wercplsupport, diagnosticshub.standardcollector.service |
| Безопасность | WdNisSvc (сетевая инспекция Defender) |
| Печать/сканеры | PrintNotify, stisvc (Spooler не тронут) |
| Хранилище | SDRSVC, smphost |
| Удалённый доступ | RemoteAccess, SessionEnv, TermService, UmRdpService, WinRM, RemoteRegistry |
| Периферия | TabletInputService, WacomPen, DsmSvc |
| Учётки и Store | wlidsvc, TokenBroker, InstallService, NgcSvc |
| Per-user (все инстансы) | cbdhsvc, PimIndexMaintenanceSvc, MessagingService, UnistoreSvc, UdkUserSvc, DevicesFlowUserSvc |
| Прочее | AssignedAccessManagerSvc, BDESVC, EFS, MSiSCSI, ScPolicySvc, SharedAccess, TapiSrv, WbioSrvc, Ndu |
| Xbox | XblAuthManager, XblGameSave, XboxNetApiSvc, XboxGipSvc |
| Легаси | Fax, MapsBroker, TrkWks, fhsvc, dmwappushservice, SEMgrSvc, PhoneSvc, RetailDemo, SCardSvr, WMPNetworkSvc, WpcMonSvc |
</details>

<details>
<summary>Блок Р — 26 служб (manual/demand)</summary>

diagsvc, pla, VSS, swprv, FrameServer, DeviceAssociationService, LicenseManager,
ClipSVC, seclogon, UserDataSvc, NPSMSvc, ConsentUxUserSvc, BcastDVRUserService,
Netlogon, PerfHost, QWAVE, ShellHWDetection, svsvc, TimeBrokerSvc, wlpasvc,
CertPropSvc, wcncsvc, SysMain, PcaSvc, WwanSvc, lfsvc
</details>

<details>
<summary>Задачи планировщика (17, отключаются)</summary>

Compatibility Appraiser, ProgramDataUpdater, CEIP (Consolidator, UsbCeip,
KernelCeipTask), Autochk Proxy, DiskDiagnosticDataCollector, WER QueueReporting,
Siuf DmClient, DmClientOnScenarioDownload, Maps (Toast/Update), Device Information,
CreateObjectTask, PushToInstall (LoginCheck, Registration)
</details>

## Установка

Скачай exe со страницы [Releases](../../releases) — Python не нужен.
Или запусти из исходников:

