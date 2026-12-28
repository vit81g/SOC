[Главная](../README.md) · [Уровни](../procedures/levels.md) · [Уведомить ИБ](../procedures/notice.md) · [Ответить SOC](../procedures/response.md)

# Linux, Ubuntu и Astra Linux

[Все действия](README.md) · [ТП](../helpdesk/README.md) · [Администраторы](../admins/README.md)

Связанные тактики — [TA0002](../mitre/README.md#ta0002) · [TA0003](../mitre/README.md#ta0003) · [TA0004](../mitre/README.md#ta0004) · [TA0005](../mitre/README.md#ta0005) · [TA0006](../mitre/README.md#ta0006) · [TA0112](../mitre/README.md#ta0112)

| Действие | Примеры | Уровень |
| --- | --- | --- |
| <a id="op106"></a>Штатное повышение прав | sudo для разрешённой команды | 🟢 Низкий |
| <a id="op107"></a>Привилегированная оболочка вне штатной процедуры | sudo -i, su - | 🟠 Высокий |
| <a id="op108"></a>Изменение конфигурации SSH | /etc/ssh/sshd_config | 🟠 Высокий |
| <a id="op109"></a>Разрешение удалённого входа root | Изменение PermitRootLogin | 🔴 Критический |
| <a id="op110"></a>Изменение ключей и полномочий | authorized_keys, /etc/sudoers, /etc/sudoers.d/ | 🔴 Критический |
| <a id="op111"></a>Доступ к защищённым данным | Чтение или копирование /etc/shadow вне штатных процессов | 🔴 Критический |
| <a id="op112"></a>Автозапуск | Cron, службы и таймеры systemd | 🟠 Высокий |
| <a id="op113"></a>Изменение сетевой фильтрации | iptables, nftables, ufw, firewalld | 🟠 Высокий |
| <a id="op114"></a>Отключение механизмов защиты | SELinux, AppArmor, механизмы защиты Astra Linux | 🔴 Критический |
| <a id="op115"></a>Остановка аудита или очистка истории | auditd, rsyslog, агент KUMA, /var/log, journald, история Bash | 🔴 Критический |
| <a id="op116"></a>Массовое изменение прав | Рекурсивное изменение владельцев и разрешений | 🟠 Высокий |
| <a id="op117"></a>Запуск привилегированных контейнеров | Расширенные права и доступ к ресурсам хоста | 🔴 Критический |
| <a id="op118"></a>Запуск непроверенных внешних сценариев | Скрипты установки и диагностики | 🔴 Критический |


При диагностике нехватки места различайте временные файлы приложения и журналы аудита. Очистку журнала Security в Windows можно проверить по [событию 1102](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-1102).
