[Главная](../README.md) · [Уровни](../procedures/levels.md) · [Уведомить ИБ](../procedures/notice.md) · [Ответить SOC](../procedures/response.md)

# Предлагаемый перечень административного ПО

Статус относится к указанному способу использования. Например, [Microsoft Sysinternals](https://learn.microsoft.com/en-us/sysinternals/downloads/sysinternals-suite) включает инструменты с разным назначением. Просмотр дескриптора файла и чтение памяти LSASS требуют разного уровня контроля.

| Инструменты | Предлагаемый порядок |
| --- | --- |
| Process Explorer, Process Monitor, Handle, TCPView, Autoruns | Разрешить для диагностики по заявке |
| Wireshark, ProcDump | Уведомление для захвата трафика или дампа приложения. Отдельное согласование для защищённых процессов |
| PsExec, Nmap, Advanced IP Scanner | Согласование применения инструмента и уведомление о конкретных работах |
| RegRipper | Для ИБ или по отдельному согласованию |
| AnyDesk, TeamViewer, RustDesk | Запретить вне утверждённого перечня |
| Mimikatz, LaZagne, Hashcat, John the Ripper, BloodHound, SharpHound | Запретить для ТП. Запросы передавать в ИБ |
