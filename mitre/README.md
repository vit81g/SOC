[Главная](../README.md) · [Уровни](../procedures/levels.md) · [Уведомить ИБ](../procedures/notice.md) · [Ответить SOC](../procedures/response.md)

<a id="matrix"></a>

# Навигация по MITRE ATT&CK Enterprise

**[Поиск по задачам ТП](../actions/README.md) · [Ответ SOC](../procedures/response.md) · [Шаблон уведомления](../procedures/notice.md)**

Тактика описывает возможную цель, техника — способ её достижения. Здесь выбраны тактики [Enterprise ATT&CK](https://attack.mitre.org/tactics/enterprise/), для которых есть примеры из памятки. Порядок начинается с диагностики сети и не задаёт этапы атаки.

| Тактика | Что уточнит SOC |
| --- | --- |
| [TA0007 · Изучение инфраструктуры](#ta0007) | Какие адреса и объекты AD входили в заявку? |
| [TA0002 · Выполнение команд](#ta0002) | Кто запустил сценарий, на каких узлах и из какого источника? |
| [TA0003 · Закрепление](#ta0003) | Какой механизм сохраняет доступ после перезагрузки и когда его удалят? |
| [TA0004 · Повышение привилегий](#ta0004) | Какую роль и на какой срок разрешили выдать? |
| [TA0005 · Сокрытие активности](#ta0005) | Что скрывает команда и зачем удалялась история? |
| [TA0112 · Нарушение работы средств защиты](#ta0112) | Что перестало защищать систему или поступать в SIEM? Как проверили восстановление? |
| [TA0006 · Доступ к учётным данным](#ta0006) | Какие секреты могли попасть в дамп или файл? Кто имеет доступ к результату? |
| [TA0008 · Перемещение между системами](#ta0008) | Каковы источник и назначение сеанса? Требовался ли PAM? |
| [TA0009 · Сбор данных](#ta0009) | Какие данные собраны, где хранится копия и когда её удалят? |
| [TA0011 · Удалённое управление и связь](#ta0011) | Кто контролирует второй конец соединения и остаётся ли доступ после работ? |
| [TA0010 · Вывод данных за пределы инфраструктуры](#ta0010) | Какой получатель согласован и что фактически отправлено? |
| [TA0040 · Воздействие на системы и данные](#ta0040) | Что стало недоступно? Сохранились ли проверенные резервные копии? |

**Как читать таблицы.** Нажмите на действие для перехода к примерам, на идентификатор — для проверки по MITRE. Уровень определяет предлагаемый порядок работ ТП. Он не является оценкой MITRE или приоритетом инцидента. Техника относится только к соответствующей части операции и только при наличии контекста.

Например, проверка доступности узлов внутри сети может напоминать T1018, а поиск открытых портов — T1046. Запуск ProcDump для диагностики приложения сам по себе не указывает на T1003.001. Для этой подтехники важен доступ к памяти LSASS с целью получения учётных данных.

В каталоге сохранены все 113 исходных позиций. Для 40 из них отдельная техника не назначена. Например, время входа или наличие переносимой утилиты сами по себе не раскрывают цель действий.

<a id="ta0007"></a>

### Изучение инфраструктуры · [TA0007 Discovery](https://attack.mitre.org/tactics/TA0007/)

**Вопрос SOC.** Какие адреса и объекты AD входили в заявку?

| Действие | Техника или подтехника ATT&CK | Уровень согласования |
| --- | --- | --- |
| [Сканирование узлов и портов](../actions/discovery.md#op6) | [T1046 Network Service Discovery](https://attack.mitre.org/techniques/T1046/) | 🟠 Высокий |
| [Массовая проверка доступности](../actions/discovery.md#op7) | [T1018 Remote System Discovery](https://attack.mitre.org/techniques/T1018/) | 🟡 Средний |
| [Инвентаризация домена](../actions/discovery.md#op9) | [T1087 Account Discovery](https://attack.mitre.org/techniques/T1087/)<br>[T1069 Permission Groups Discovery](https://attack.mitre.org/techniques/T1069/)<br>[T1482 Domain Trust Discovery](https://attack.mitre.org/techniques/T1482/) | 🟠 Высокий |
| [Поиск сетевых ресурсов и средств защиты](../actions/discovery.md#op10) | [T1135 Network Share Discovery](https://attack.mitre.org/techniques/T1135/)<br>[T1518.001 Security Software Discovery](https://attack.mitre.org/techniques/T1518/001/) | 🟠 Высокий |
| [Перечисление групп и их участников](../actions/discovery.md#op12) | [T1069 Permission Groups Discovery](https://attack.mitre.org/techniques/T1069/) | 🔴 Критический |
| [Перечисление процессов](../actions/tools.md#op13) | [T1057 Process Discovery](https://attack.mitre.org/techniques/T1057/) | 🟡 Средний |
| [Локальная диагностика](../actions/scripts.md#op77) | [T1007 System Service Discovery](https://attack.mitre.org/techniques/T1007/)<br>[T1057 Process Discovery](https://attack.mitre.org/techniques/T1057/) | 🟢 Низкий |

[К тактикам](#matrix) · [К задачам ТП](../actions/README.md)

<a id="ta0002"></a>

### Выполнение команд · [TA0002 Execution](https://attack.mitre.org/tactics/TA0002/)

**Вопрос SOC.** Кто запустил сценарий, на каких узлах и из какого источника?

| Действие | Техника или подтехника ATT&CK | Уровень согласования |
| --- | --- | --- |
| [Запуск задания Windows](../actions/windows.md#op49) | [T1053.005 Scheduled Task](https://attack.mitre.org/techniques/T1053/005/) | 🟠 Высокий |
| [Cron и таймеры systemd](../actions/linux.md#op112) | [T1053.003 Cron](https://attack.mitre.org/techniques/T1053/003/)<br>[T1053.006 Systemd Timers](https://attack.mitre.org/techniques/T1053/006/) | 🟠 Высокий |
| [Массовый запуск PowerShell](../actions/scripts.md#op78) | [T1059.001 PowerShell](https://attack.mitre.org/techniques/T1059/001/) | 🟠 Высокий |
| [Запуск PowerShell на удалённом узле](../actions/scripts.md#op82) | [T1059.001 PowerShell](https://attack.mitre.org/techniques/T1059/001/) | 🟠 Высокий |
| [Запуск внешнего сценария через shell](../actions/linux.md#op118) | [T1059.004 Unix Shell](https://attack.mitre.org/techniques/T1059/004/) | 🔴 Критический |

[К тактикам](#matrix) · [К задачам ТП](../actions/README.md)

<a id="ta0003"></a>

### Закрепление · [TA0003 Persistence](https://attack.mitre.org/tactics/TA0003/)

**Вопрос SOC.** Какой механизм сохраняет доступ после перезагрузки и когда его удалят?

| Действие | Техника или подтехника ATT&CK | Уровень согласования |
| --- | --- | --- |
| [Добавление программы в автозагрузку](../actions/registry.md#op32) | [T1547.001 Registry Run Keys / Startup Folder](https://attack.mitre.org/techniques/T1547/001/) | 🟠 Высокий |
| [Изменение службы Windows](../actions/registry.md#op33) | [T1543.003 Windows Service](https://attack.mitre.org/techniques/T1543/003/) | 🟠 Высокий |
| [Создание службы Windows](../actions/windows.md#op49) | [T1543.003 Windows Service](https://attack.mitre.org/techniques/T1543/003/) | 🟠 Высокий |
| [Создание локального пользователя](../actions/accounts.md#op61) | [T1136.001 Local Account](https://attack.mitre.org/techniques/T1136/001/) | 🟡 Средний |
| [Включение отключённой записи](../actions/accounts.md#op64) | [T1098 Account Manipulation](https://attack.mitre.org/techniques/T1098/) | 🟠 Высокий |
| [Добавление SSH-ключа в authorized_keys](../actions/linux.md#op110) | [T1098.004 SSH Authorized Keys](https://attack.mitre.org/techniques/T1098/004/) | 🔴 Критический |
| [Служба systemd](../actions/linux.md#op112) | [T1543.002 Systemd Service](https://attack.mitre.org/techniques/T1543/002/) | 🟠 Высокий |

[К тактикам](#matrix) · [К задачам ТП](../actions/README.md)

<a id="ta0004"></a>

### Повышение привилегий · [TA0004 Privilege Escalation](https://attack.mitre.org/tactics/TA0004/)

**Вопрос SOC.** Какую роль и на какой срок разрешили выдать?

| Действие | Техника или подтехника ATT&CK | Уровень согласования |
| --- | --- | --- |
| [Назначение локальных прав](../actions/accounts.md#op62) | [T1098.007 Additional Local or Domain Groups](https://attack.mitre.org/techniques/T1098/007/) | 🟠 Высокий |
| [Изменение привилегированных групп домена](../actions/accounts.md#op63) | [T1098.007 Additional Local or Domain Groups](https://attack.mitre.org/techniques/T1098/007/) | 🔴 Критический |
| [Изменение прав через параметры учётной записи](../actions/accounts.md#op68) | [T1098 Account Manipulation](https://attack.mitre.org/techniques/T1098/) | 🔴 Критический |
| [Штатный sudo как пример для сравнения](../actions/linux.md#op106) | [T1548.003 Sudo and Sudo Caching](https://attack.mitre.org/techniques/T1548/003/) | 🟢 Низкий |
| [Повышение прав через sudo](../actions/linux.md#op107) | [T1548.003 Sudo and Sudo Caching](https://attack.mitre.org/techniques/T1548/003/) | 🟠 Высокий |

[К тактикам](#matrix) · [К задачам ТП](../actions/README.md)

<a id="ta0005"></a>

### Сокрытие активности · [TA0005 Stealth](https://attack.mitre.org/tactics/TA0005/)

**Вопрос SOC.** Что скрывает команда и зачем удалялась история?

| Действие | Техника или подтехника ATT&CK | Уровень согласования |
| --- | --- | --- |
| [Скрытие окна процесса](../actions/scripts.md#op80) | [T1564.003 Hidden Window](https://attack.mitre.org/techniques/T1564/003/) | 🟠 Высокий |
| [Очистка истории Bash](../actions/linux.md#op115) | [T1070.003 Clear Command History](https://attack.mitre.org/techniques/T1070/003/) | 🔴 Критический |

[К тактикам](#matrix) · [К задачам ТП](../actions/README.md)

<a id="ta0112"></a>

### Нарушение работы средств защиты · [TA0112 Defense Impairment](https://attack.mitre.org/tactics/TA0112/)

**Вопрос SOC.** Что перестало защищать систему или поступать в SIEM? Как проверили восстановление?

| Действие | Техника или подтехника ATT&CK | Уровень согласования |
| --- | --- | --- |
| [Изменение защиты LSA](../actions/registry.md#op29) | [T1112 Modify Registry](https://attack.mitre.org/techniques/T1112/) | 🔴 Критический |
| [Изменение параметров WDigest](../actions/registry.md#op30) | [T1112 Modify Registry](https://attack.mitre.org/techniques/T1112/) | 🔴 Критический |
| [Настройка автоматического входа](../actions/registry.md#op31) | [T1112 Modify Registry](https://attack.mitre.org/techniques/T1112/) | 🔴 Критический |
| [Изменение параметров UAC](../actions/registry.md#op34) | [T1112 Modify Registry](https://attack.mitre.org/techniques/T1112/) | 🔴 Критический |
| [Изменение политик антивируса](../actions/registry.md#op35) | [T1685 Disable or Modify Tools](https://attack.mitre.org/techniques/T1685/)<br>[T1112 Modify Registry](https://attack.mitre.org/techniques/T1112/) | 🔴 Критический |
| [Изменение правил сетевого экрана](../actions/registry.md#op36) | [T1686.003 Windows Host Firewall](https://attack.mitre.org/techniques/T1686/003/) | 🟠 Высокий |
| [Изменение доменных политик](../actions/windows.md#op46) | [T1484.001 Group Policy Modification](https://attack.mitre.org/techniques/T1484/001/) | 🔴 Критический |
| [Приостановка защиты](../actions/protection.md#op54) | [T1685 Disable or Modify Tools](https://attack.mitre.org/techniques/T1685/) | 🔴 Критический |
| [Удаление агентов или остановка их служб](../actions/protection.md#op55) | [T1685 Disable or Modify Tools](https://attack.mitre.org/techniques/T1685/) | 🔴 Критический |
| [Ослабление политик](../actions/protection.md#op56) | [T1685 Disable or Modify Tools](https://attack.mitre.org/techniques/T1685/) | 🔴 Критический |
| [Отключение межсетевого экрана](../actions/protection.md#op57) | [T1686.003 Windows Host Firewall](https://attack.mitre.org/techniques/T1686/003/) | 🔴 Критический |
| [Изменение правил фильтрации](../actions/protection.md#op58) | [T1686 Disable or Modify System Firewall](https://attack.mitre.org/techniques/T1686/) | 🟠 Высокий |
| [Прекращение передачи событий](../actions/protection.md#op59) | [T1685 Disable or Modify Tools](https://attack.mitre.org/techniques/T1685/) | 🔴 Критический |
| [Отключение второго фактора](../actions/accounts.md#op67) | [T1556.006 Multi-Factor Authentication](https://attack.mitre.org/techniques/T1556/006/) | 🔴 Критический |
| [Отключение журналирования](../actions/scripts.md#op85) | [T1685 Disable or Modify Tools](https://attack.mitre.org/techniques/T1685/) | 🔴 Критический |
| [Очистка журналов](../actions/recovery.md#op86) | [T1685.005 Clear Windows Event Logs](https://attack.mitre.org/techniques/T1685/005/) | 🔴 Критический |
| [Отключение аудита](../actions/recovery.md#op87) | [T1685.001 Disable or Modify Windows Event Log](https://attack.mitre.org/techniques/T1685/001/) | 🔴 Критический |
| [Сокращение срока хранения](../actions/recovery.md#op88) | [T1685.001 Disable or Modify Windows Event Log](https://attack.mitre.org/techniques/T1685/001/) | 🟠 Высокий |
| [Ослабление правил сетевого экрана на устройстве](../actions/network.md#op104) | [T1686.002 Network Device Firewall](https://attack.mitre.org/techniques/T1686/002/) | 🟠 Высокий |
| [Изменение сетевой фильтрации](../actions/linux.md#op113) | [T1686 Disable or Modify System Firewall](https://attack.mitre.org/techniques/T1686/) | 🟠 Высокий |
| [Отключение механизмов защиты](../actions/linux.md#op114) | [T1685 Disable or Modify Tools](https://attack.mitre.org/techniques/T1685/) | 🔴 Критический |
| [Отключение auditd или очистка системных журналов](../actions/linux.md#op115) | [T1685.004 Disable or Modify Linux Audit System Log](https://attack.mitre.org/techniques/T1685/004/)<br>[T1685.006 Clear Linux or Mac System Logs](https://attack.mitre.org/techniques/T1685/006/) | 🔴 Критический |

[К тактикам](#matrix) · [К задачам ТП](../actions/README.md)

<a id="ta0006"></a>

### Доступ к учётным данным · [TA0006 Credential Access](https://attack.mitre.org/tactics/TA0006/)

**Вопрос SOC.** Какие секреты могли попасть в дамп или файл? Кто имеет доступ к результату?

| Действие | Техника или подтехника ATT&CK | Уровень согласования |
| --- | --- | --- |
| [Захват трафика с возможным доступом к секретам](../actions/discovery.md#op11) | [T1040 Network Sniffing](https://attack.mitre.org/techniques/T1040/) | 🟠 Высокий |
| [Извлечение сохранённых паролей](../actions/tools.md#op19) | [T1555 Credentials from Password Stores](https://attack.mitre.org/techniques/T1555/) | 🔴 Критический |
| [Подбор и проверка паролей](../actions/tools.md#op20) | [T1110.002 Password Cracking](https://attack.mitre.org/techniques/T1110/002/) | 🔴 Критический |
| [Чтение памяти или создание дампа LSASS](../actions/credentials.md#op21) | [T1003.001 LSASS Memory](https://attack.mitre.org/techniques/T1003/001/) | 🔴 Критический |
| [Копирование базы Active Directory](../actions/credentials.md#op23) | [T1003.003 NTDS](https://attack.mitre.org/techniques/T1003/003/) | 🔴 Критический |
| [Извлечение сохранённых секретов](../actions/credentials.md#op24) | [T1555.003 Credentials from Web Browsers](https://attack.mitre.org/techniques/T1555/003/)<br>[T1555.004 Windows Credential Manager](https://attack.mitre.org/techniques/T1555/004/) | 🔴 Критический |
| [Массовый поиск секретов в файлах](../actions/credentials.md#op25) | [T1552.001 Credentials In Files](https://attack.mitre.org/techniques/T1552/001/) | 🟠 Высокий |
| [Поиск незащищённых закрытых ключей](../actions/credentials.md#op26) | [T1552 Unsecured Credentials](https://attack.mitre.org/techniques/T1552/) | 🔴 Критический |
| [Чтение защищённых данных или экспорт](../actions/registry.md#op27) | [T1003.002 Security Account Manager](https://attack.mitre.org/techniques/T1003/002/)<br>[T1003.004 LSA Secrets](https://attack.mitre.org/techniques/T1003/004/) | 🔴 Критический |
| [Совместная выгрузка кустов](../actions/registry.md#op28) | [T1003.002 Security Account Manager](https://attack.mitre.org/techniques/T1003/002/)<br>[T1003.004 LSA Secrets](https://attack.mitre.org/techniques/T1003/004/) | 🔴 Критический |
| [Попытки входа под множеством имён](../actions/logons.md#op71) | [T1110 Brute Force](https://attack.mitre.org/techniques/T1110/) | 🔴 Критический |
| [Повторные запросы MFA](../actions/logons.md#op76) | [T1621 Multi-Factor Authentication Request Generation](https://attack.mitre.org/techniques/T1621/) | 🟠 Высокий |
| [Доступ к защищённым данным](../actions/linux.md#op111) | [T1003.008 /etc/passwd and /etc/shadow](https://attack.mitre.org/techniques/T1003/008/) | 🔴 Критический |

[К тактикам](#matrix) · [К задачам ТП](../actions/README.md)

<a id="ta0008"></a>

### Перемещение между системами · [TA0008 Lateral Movement](https://attack.mitre.org/tactics/TA0008/)

**Вопрос SOC.** Каковы источник и назначение сеанса? Требовался ли PAM?

| Действие | Техника или подтехника ATT&CK | Уровень согласования |
| --- | --- | --- |
| [Обход обязательного PAM](../actions/remote-access.md#op39) | [T1021.001 Remote Desktop Protocol](https://attack.mitre.org/techniques/T1021/001/)<br>[T1021.004 SSH](https://attack.mitre.org/techniques/T1021/004/) | 🔴 Критический |
| [Массовые сеансы](../actions/remote-access.md#op40) | [T1021.001 Remote Desktop Protocol](https://attack.mitre.org/techniques/T1021/001/)<br>[T1021.004 SSH](https://attack.mitre.org/techniques/T1021/004/)<br>[T1021.006 Windows Remote Management](https://attack.mitre.org/techniques/T1021/006/) | 🟠 Высокий |
| [Сеанс WinRM](../actions/scripts.md#op82) | [T1021.006 Windows Remote Management](https://attack.mitre.org/techniques/T1021/006/) | 🟠 Высокий |

[К тактикам](#matrix) · [К задачам ТП](../actions/README.md)

<a id="ta0009"></a>

### Сбор данных · [TA0009 Collection](https://attack.mitre.org/tactics/TA0009/)

**Вопрос SOC.** Какие данные собраны, где хранится копия и когда её удалят?

| Действие | Техника или подтехника ATT&CK | Уровень согласования |
| --- | --- | --- |
| [Сбор из сетевой папки и архивирование](../actions/data.md#op92) | [T1039 Data from Network Shared Drive](https://attack.mitre.org/techniques/T1039/)<br>[T1560.001 Archive via Utility](https://attack.mitre.org/techniques/T1560/001/) | 🟠 Высокий |

[К тактикам](#matrix) · [К задачам ТП](../actions/README.md)

<a id="ta0011"></a>

### Удалённое управление и связь · [TA0011 Command and Control](https://attack.mitre.org/tactics/TA0011/)

**Вопрос SOC.** Кто контролирует второй конец соединения и остаётся ли доступ после работ?

| Действие | Техника или подтехника ATT&CK | Уровень согласования |
| --- | --- | --- |
| [Несогласованное управление рабочим столом](../actions/remote-access.md#op37) | [T1219.002 Remote Desktop Software](https://attack.mitre.org/techniques/T1219/002/) | 🔴 Критический |
| [Настройка постоянного доступа](../actions/remote-access.md#op38) | [T1219 Remote Access Tools](https://attack.mitre.org/techniques/T1219/) | 🔴 Критический |
| [Проксирование трафика](../actions/remote-access.md#op41) | [T1090 Proxy](https://attack.mitre.org/techniques/T1090/) | 🔴 Критический |
| [Создание туннелей](../actions/remote-access.md#op42) | [T1572 Protocol Tunneling](https://attack.mitre.org/techniques/T1572/) | 🔴 Критический |
| [Загрузка внешнего инструмента](../actions/scripts.md#op83) | [T1105 Ingress Tool Transfer](https://attack.mitre.org/techniques/T1105/) | 🟠 Высокий |

[К тактикам](#matrix) · [К задачам ТП](../actions/README.md)

<a id="ta0010"></a>

### Вывод данных за пределы инфраструктуры · [TA0010 Exfiltration](https://attack.mitre.org/tactics/TA0010/)

**Вопрос SOC.** Какой получатель согласован и что фактически отправлено?

| Действие | Техника или подтехника ATT&CK | Уровень согласования |
| --- | --- | --- |
| [Передача во внешние хранилища](../actions/data.md#op94) | [T1567.002 Exfiltration to Cloud Storage](https://attack.mitre.org/techniques/T1567/002/)<br>[T1052.001 Exfiltration over USB](https://attack.mitre.org/techniques/T1052/001/) | 🔴 Критический |
| [Загрузка на публичные сервисы анализа](../actions/data.md#op96) | [T1567 Exfiltration Over Web Service](https://attack.mitre.org/techniques/T1567/) | 🔴 Критический |
| [Передача данных внешним ИИ-сервисам](../actions/data.md#op97) | [T1567 Exfiltration Over Web Service](https://attack.mitre.org/techniques/T1567/) | 🔴 Критический |

[К тактикам](#matrix) · [К задачам ТП](../actions/README.md)

<a id="ta0040"></a>

### Воздействие на системы и данные · [TA0040 Impact](https://attack.mitre.org/tactics/TA0040/)

**Вопрос SOC.** Что стало недоступно? Сохранились ли проверенные резервные копии?

| Действие | Техника или подтехника ATT&CK | Уровень согласования |
| --- | --- | --- |
| [Удаление точек восстановления](../actions/recovery.md#op89) | [T1490 Inhibit System Recovery](https://attack.mitre.org/techniques/T1490/) | 🔴 Критический |
| [Отключение резервирования](../actions/recovery.md#op90) | [T1490 Inhibit System Recovery](https://attack.mitre.org/techniques/T1490/) | 🔴 Критический |
| [Безвозвратное удаление](../actions/recovery.md#op91) | [T1485 Data Destruction](https://attack.mitre.org/techniques/T1485/) | 🟠 Высокий |
| [Массовое уничтожение файлов](../actions/data.md#op92) | [T1485 Data Destruction](https://attack.mitre.org/techniques/T1485/) | 🟠 Высокий |
| [Шифрование, блокирующее доступ к данным](../actions/data.md#op93) | [T1486 Data Encrypted for Impact](https://attack.mitre.org/techniques/T1486/) | 🔴 Критический |

[К тактикам](#matrix) · [К задачам ТП](../actions/README.md)
