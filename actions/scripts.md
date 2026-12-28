[Главная](../README.md) · [Уровни](../procedures/levels.md) · [Уведомить ИБ](../procedures/notice.md) · [Ответить SOC](../procedures/response.md)

# PowerShell и другие сценарии

[Все действия](README.md) · [ТП](../helpdesk/README.md) · [Администраторы](../admins/README.md)

Связанные тактики — [TA0002](../mitre/README.md#ta0002) · [TA0005](../mitre/README.md#ta0005) · [TA0007](../mitre/README.md#ta0007) · [TA0008](../mitre/README.md#ta0008) · [TA0011](../mitre/README.md#ta0011) · [TA0112](../mitre/README.md#ta0112)

| Действие | Примеры | Уровень |
| --- | --- | --- |
| <a id="op77"></a>Локальная диагностика | Получение списка служб или процессов | 🟢 Низкий |
| <a id="op78"></a>Массовое выполнение | Запуск скрипта на группе компьютеров | 🟠 Высокий |
| <a id="op79"></a>Запуск непроверенного кода | Загрузка сценария из интернета с последующим выполнением | 🔴 Критический |
| <a id="op80"></a>Закодированные или скрытые команды | EncodedCommand, обфускация, необоснованный скрытый запуск | 🟠 Высокий |
| <a id="op81"></a>Изменение ограничений | Смена ExecutionPolicy | 🟠 Высокий |
| <a id="op82"></a>Удалённый запуск вне штатной процедуры | PowerShell Remoting, WMI, WinRM | 🟠 Высокий |
| <a id="op83"></a>Нетипичная загрузка файлов | BITSAdmin, CertUtil | 🟠 Высокий |
| <a id="op84"></a>Запуск из временных каталогов | Temp, AppData, Downloads | 🟡 Средний |
| <a id="op85"></a>Отключение журналирования | Script Block Logging, Module Logging | 🔴 Критический |
