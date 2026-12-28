[Главная](../README.md) · [Уровни](../procedures/levels.md) · [Уведомить ИБ](../procedures/notice.md) · [Ответить SOC](../procedures/response.md)

# Критические разделы реестра Windows

[Все действия](README.md) · [ТП](../helpdesk/README.md) · [Администраторы](../admins/README.md)

Связанные тактики — [TA0003](../mitre/README.md#ta0003) · [TA0006](../mitre/README.md#ta0006) · [TA0112](../mitre/README.md#ta0112)

| Действие | Примеры | Уровень |
| --- | --- | --- |
| <a id="op27"></a>Чтение защищённых данных или экспорт | `HKLM\SAM`, `HKLM\SECURITY` | 🔴 Критический |
| <a id="op28"></a>Совместная выгрузка кустов | `HKLM\SYSTEM вместе с SAM или SECURITY` | 🔴 Критический |
| <a id="op29"></a>Изменение защиты LSA | `HKLM\SYSTEM\CurrentControlSet\Control\Lsa` | 🔴 Критический |
| <a id="op30"></a>Изменение параметров WDigest | `HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\WDigest` | 🔴 Критический |
| <a id="op31"></a>Настройка автоматического входа | `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon` | 🔴 Критический |
| <a id="op32"></a>Добавление программы в автозагрузку | `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run`, `HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run` | 🟠 Высокий |
| <a id="op33"></a>Изменение служб и драйверов | `HKLM\SYSTEM\CurrentControlSet\Services` | 🟠 Высокий |
| <a id="op34"></a>Изменение параметров UAC | `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System` | 🔴 Критический |
| <a id="op35"></a>Изменение политик антивируса | `HKLM\SOFTWARE\Policies\Microsoft\Windows Defender` | 🔴 Критический |
| <a id="op36"></a>Изменение правил сетевого экрана | `HKLM\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters\FirewallPolicy` | 🟠 Высокий |
