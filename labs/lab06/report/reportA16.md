---
## Front matter
title: "Отчет по лабораторной работе № 16"
subtitle: "Базовая защита от атак типа «brute force»"
author: "Виноградова Мария Андреевна"

## Generic otions
lang: ru-RU
toc-title: "Содержание"

## Bibliography
bibliography: bib/cite.bib
csl: pandoc/csl/gost-r-7-0-5-2008-numeric.csl

## Pdf output format
toc: true
toc-depth: 2
lof: true
lot: true
fontsize: 12pt
linestretch: 1.5
papersize: a4
documentclass: scrreprt
## I18n polyglossia
polyglossia-lang:
  name: russian
  options:
    - spelling=modern
    - babelshorthands=true
polyglossia-otherlangs:
  name: english
## I18n babel
babel-lang: russian
babel-otherlangs: english
## Fonts
mainfont: IBM Plex Serif
romanfont: IBM Plex Serif
sansfont: IBM Plex Sans
monofont: IBM Plex Mono
mathfont: STIX Two Math
mainfontoptions: Ligatures=Common,Ligatures=TeX,Scale=0.94
romanfontoptions: Ligatures=Common,Ligatures=TeX,Scale=0.94
sansfontoptions: Ligatures=Common,Scale=MatchLowercase,Scale=0.94
monofontoptions: Scale=MatchLowercase,Scale=0.94,FakeStretch=0.9
mathfontoptions:
## Biblatex
biblatex: true
biblio-style: "gost-numeric"
biblatexoptions:
  - parentracker=true
  - backend=biber
  - hyperref=auto
  - language=auto
  - autolang=other*
  - citestyle=gost-numeric
## Pandoc-crossref LaTeX customization
figureTitle: "Рис."
tableTitle: "Таблица"
listingTitle: "Листинг"
lofTitle: "Список иллюстраций"
lotTitle: "Список таблиц"
lolTitle: "Листинги"
## Misc options
indent: true
header-includes:
  - \usepackage{indentfirst}
  - \usepackage{float}
  - \floatplacement{figure}{H}
---

# Цель работы

Получить навыки работы с программным средством Fail2ban для обеспечения базовой защиты от атак типа «brute force».

# Задание

1. Установите и настройте Fail2ban для отслеживания работы установленных на сервере служб (см. раздел 16.4.1).
2. Проверьте работу Fail2ban посредством попыток несанкционированного доступа с клиента на сервер через SSH (см. раздел 16.4.2).
3. Напишите скрипт для Vagrant, фиксирующий действия по установке и настройке Fail2ban (см. раздел 16.4.3).

# Выполнение лабораторной работы

## Защита с помощью Fail2ban

Выполнение работы производится в соответствии с методическими указаниями [1]. На сервере устанавливаем fail2ban с помощью пакетного менеджера `dnf`: `sudo dnf -y install fail2ban` (рис. [-@fig:001]). В процессе установки из репозитория `epel` скачиваются и устанавливаются основные пакеты и зависимости (`fail2ban-firewalld`, `fail2ban-selinux`, `fail2ban-sendmail`, `fail2ban-server`).

![Установка пакета fail2ban на сервере](/home/mavinogradova/skreens/lbA16/1.png){#fig:001 width=70%}

Запускаем сервер fail2ban, добавляем его в автозагрузку и проверяем статус службы: `sudo systemctl start fail2ban`, `sudo systemctl enable fail2ban`, `sudo systemctl status fail2ban --no-pager` (рис. [-@fig:002]). В выводе команды видно, что служба активна (`active (running)`) и включена в автозагрузку (`enabled`).

![Запуск службы fail2ban и проверка статуса](/home/mavinogradova/skreens/lbA16/2.png){#fig:002 width=70%}

В дополнительном терминале запускаем просмотр журнала событий fail2ban: `sudo tail -f /var/log/fail2ban.log` (рис. [-@fig:003]). В логах отображаются строки успешного запуска службы (`Starting Fail2ban v1.1.0`) и создания новой базы данных.

![Просмотр журнала событий fail2ban](/home/mavinogradova/skreens/lbA16/3.png){#fig:003 width=70%}

Создаем файл с локальной конфигурацией fail2ban и открываем его для редактирования: `sudo touch /etc/fail2ban/jail.d/customisation.local`, `sudo nano /etc/fail2ban/jail.d/customisation.local` (рис. [-@fig:004]).

![Создание файла локальной конфигурации customisation.local](/home/mavinogradova/skreens/lbA16/4.png){#fig:004 width=70%}

В файле `/etc/fail2ban/jail.d/customisation.local` задаем время блокирования на 1 час (в секундах) и включаем защиту SSH (рис. [-@fig:005]). В секцию `[DEFAULT]` добавляем строку `bantime = 3600`, а также включаем правила `[sshd]`, `[sshd-ddos]` и `[selinux-ssh]` с параметром `enabled = true` [1].

![Настройка времени блокировки и защиты SSH в customisation.local](/home/mavinogradova/skreens/lbA16/5.png){#fig:005 width=70%}

Перезапускаем fail2ban и смотрим журнал событий: `sudo systemctl restart fail2ban`, `sudo tail -f /var/log/fail2ban.log` (рис. [-@fig:006]). В логах видно успешное создание и запуск правил (jails) для защиты SSH (`sshd`, `selinux-ssh`, `sshd-ddos`), а также применение настроек `banTime: 3600`.

![Журнал событий после перезапуска fail2ban с настройками SSH](/home/mavinogradova/skreens/lbA16/6.png){#fig:006 width=70%}

В файле `/etc/fail2ban/jail.d/customisation.local` включаем защиту HTTP (рис. [-@fig:007]). Добавляем блок с правилами `[apache-auth]`, `[apache-badbots]`, `[apache-noscript]`, `[apache-overflows]`, `[apache-nohome]`, `[apache-botsearch]`, `[apache-fakegooglebot]`, `[apache-modsecurity]` и `[apache-shellshock]`, устанавливая для каждого `enabled = true`.

![Включение защиты HTTP-сервера в customisation.local](/home/mavinogradova/skreens/lbA16/7.png){#fig:007 width=70%}

Перезапускаем fail2ban и смотрим журнал событий: `sudo systemctl restart fail2ban`, `sudo tail -f /var/log/fail2ban.log` (рис. [-@fig:008]). В логах отображается успешное создание, добавление лог-файлов и запуск новых правил для веб-сервера (`apache-auth`, `apache-badbots` и др.).

![Журнал событий после включения защиты HTTP](/home/mavinogradova/skreens/lbA16/8.png){#fig:008 width=70%}

В файле `/etc/fail2ban/jail.d/customisation.local` включаем защиту почты (рис. [-@fig:009]). Добавляем блок с правилами `[postfix]`, `[postfix-rbl]`, `[dovecot]` и `[postfix-sasl]` с параметром `enabled = true`.

![Включение защиты почтовых служб в customisation.local](/home/mavinogradova/skreens/lbA16/9.png){#fig:009 width=70%}

Перезапускаем fail2ban и смотрим журнал событий: `sudo systemctl restart fail2ban`, `sudo tail -f /var/log/fail2ban.log` (рис. [-@fig:010]). В логах видно успешное создание и запуск всех ранее настроенных правил (SSH, Apache и почтовые службы `postfix`, `dovecot`). Все службы переведены в состояние `Jail is in operation now`.

![Журнал событий после включения защиты почтовых служб](/home/mavinogradova/skreens/lbA16/10.png){#fig:010 width=70%}

## Проверка работы Fail2ban

На сервере смотрим статус fail2ban, статус защиты SSH и устанавливаем максимальное количество ошибок для SSH, равное 2: `sudo fail2ban-client status`, `sudo fail2ban-client status sshd`, `sudo fail2ban-client set sshd maxretry 2` (рис. [-@fig:011]). В выводе отображается общий список из 16 активных правил (jails), детальный статус защиты SSH (список забаненных IP пока пуст) и успешное применение настройки `maxretry` [2].

![Проверка статуса fail2ban и установка maxretry для SSH](/home/mavinogradova/skreens/lbA16/11.png){#fig:011 width=70%}

С клиента пытаемся зайти по SSH на сервер с неправильным паролем (рис. [-@fig:012]). После нескольких попыток ввода неверного пароля соединение сбрасывается (`Permission denied`).

![Попытка несанкционированного входа с клиента на сервер по SSH](/home/mavinogradova/skreens/lbA16/12.png){#fig:012 width=70%}

На сервере смотрим статус защиты SSH: `sudo fail2ban-client status sshd` (рис. [-@fig:013]). В выводе видно, что Fail2ban зафиксировал ошибки (`Total failed: 3`) и успешно заблокировал IP-адрес клиента (`Currently banned: 1`, `Banned IP list: 192.168.1.30`).

![Проверка статуса SSH и подтверждение блокировки IP клиента](/home/mavinogradova/skreens/lbA16/13.png){#fig:013 width=70%}

В журнале `fail2ban.log` отображается реакция системы на попытки подбора пароля: Fail2ban фиксирует попытки входа (`Found 192.168.1.30`), а затем выносит вердикт о блокировке (`NOTICE [sshd] Ban 192.168.1.30`) (рис. [-@fig:014]). Это наглядно подтверждает срабатывание защиты.

![Запись в журнале fail2ban.log о блокировке IP клиента](/home/mavinogradova/skreens/lbA16/14.png){#fig:014 width=70%}

Разблокируем IP-адрес клиента и проверяем статус защиты SSH: `sudo fail2ban-client set sshd unbanip 192.168.1.30`, `sudo fail2ban-client status sshd` (рис. [-@fig:015]). В выводе видно, что список заблокированных (`Banned IP list`) пуст, а счетчик `Currently banned` равен 0 [2].

![Разблокировка IP-адреса клиента и проверка статуса](/home/mavinogradova/skreens/lbA16/15.png){#fig:015 width=70%}

Вносим изменение в конфигурационный файл `/etc/fail2ban/jail.d/customisation.local`, добавив в раздел по умолчанию игнорирование адреса клиента: `ignoreip = 127.0.0.1/8 192.168.1.30` (рис. [-@fig:016]).

![Добавление игнорирования IP-адреса клиента в customisation.local](/home/mavinogradova/skreens/lbA16/16.png){#fig:016 width=70%}

Перезапускаем fail2ban и смотрим журнал событий: `sudo systemctl restart fail2ban`, `sudo tail -f /var/log/fail2ban.log` (рис. [-@fig:017]). В логах видно штатный запуск всех правил без ошибок после применения настроек `ignoreip`.

![Журнал событий после перезапуска fail2ban с настройкой ignoreip](/home/mavinogradova/skreens/lbA16/17.png){#fig:017 width=70%}

Вновь пытаемся войти с клиента на сервер с неправильным паролем. В журнале `fail2ban.log` видно, как Fail2ban фиксирует попытки входа с IP-адреса `192.168.1.30`, но игнорирует их (`INFO [sshd] Ignore 192.168.1.30 by ip`), не применяя блокировку (рис. [-@fig:018]). Это подтверждает успешное срабатывание настройки `ignoreip`.

![Запись в журнале fail2ban.log об игнорировании IP клиента](/home/mavinogradova/skreens/lbA16/18.png){#fig:018 width=70%}

## Внесение изменений в настройки внутреннего окружения виртуальных машин

На виртуальной машине server переходим в каталог для внесения изменений в настройки внутреннего окружения `/vagrant/provision/server`, создаем в нём каталог `protect` с подкаталогами, копируем туда конфигурационный файл `customisation.local` и создаем исполняемый файл `protect.sh` (рис. [-@fig:019]).

![Подготовка окружения и создание скрипта protect.sh на сервере](/home/mavinogradova/skreens/lbA16/19.png){#fig:019 width=70%}

Открыв файл `protect.sh` на редактирование, прописываем в нём скрипт (рис. [-@fig:020]). Скрипт выполняет установку пакета `fail2ban`, копирование конфигурационных файлов из каталога Vagrant в системный каталог `/etc`, применение настроек SELinux с помощью `restorecon`, а также включение и запуск службы `fail2ban` [1].

![Содержимое скрипта protect.sh для сервера](/home/mavinogradova/skreens/lbA16/20.png){#fig:020 width=70%}

Для отработки созданного скрипта во время загрузки виртуальной машины server в конфигурационном файле Vagrantfile добавляем в соответствующем разделе конфигураций для сервера блок провижининга, вызывающий созданный скрипт с параметром `preserve_order: true` (рис. [-@fig:021]).

![Добавление скрипта для сервера в Vagrantfile](/home/mavinogradova/skreens/lbA16/21.png){#fig:021 width=70%}

# Выводы

В ходе выполнения лабораторной работы были получены навыки работы с программным средством Fail2ban для обеспечения базовой защиты от атак типа «brute force». Мы установили и настроили Fail2ban на сервере, включив защиту для служб SSH, HTTP и почтовых серверов, а также задав время блокировки и параметры игнорирования. В ходе проверки работы Fail2ban с клиента были совершены попытки несанкционированного доступа по SSH, в результате чего IP-адрес клиента был успешно заблокирован, а затем разблокирован. Настройка `ignoreip` подтвердила свою эффективность: после её применения попытки входа с клиента игнорировались. Все действия были автоматизированы с помощью скрипта Vagrant, что позволяет воспроизводить настройку при развертывании виртуальных машин.

# Ответы на контрольные вопросы

1. **Поясните принцип работы Fail2ban.**
Fail2ban отслеживает сетевую активность на портах узла путём сканирования текстовых лог-файлов. При выявлении программной неадекватной активности какого-то узла его IP-адрес помещается в чёрный список, а все пакеты с этого адреса блокируются путём внесения изменений в правила межсетевого экрана [1].

2. **Настройки какого файла более приоритетны: jail.conf или jail.local?**
Более приоритетными являются настройки файлов с расширением `.local` (например, `jail.local` или файлы в каталоге `/etc/fail2ban/jail.d/*.local`), так как они предназначены для локальных изменений и переопределяют значения из основного файла `jail.conf`.

3. **Как настроить оповещение администратора при срабатывании Fail2ban?**
Оповещение настраивается путём указания параметра `action` в конфигурационном файле секции (jail), который определяет действие при блокировке. Для отправки email используются действия на основе `sendmail` (например, `action_mwl`, `sendmail-whois`), которые прописываются в секции `[DEFAULT]` или конкретной службы.

4. **Поясните построчно настройки по умолчанию в конфигурационном файле /etc/fail2ban/jail.conf, относящиеся к веб-службе.**
В секциях для веб-служб (например, `[apache-auth]`) параметр `enabled = true` включает правило; `port = http,https` указывает порты; `filter = apache-auth` задаёт фильтр для поиска в логах; `logpath = /var/log/httpd/*error_log` указывает путь к лог-файлам; `maxretry` определяет число попыток до бана; `bantime` — время блокировки; `findtime` — время, за которое считаются попытки [2].

5. **Поясните построчно настройки по умолчанию в конфигурационном файле /etc/fail2ban/jail.conf, относящиеся к почтовой службе.**
В секциях для почтовых служб (например, `[postfix]`, `[dovecot]`) параметр `enabled = true` включает правило; `port = smtp,ssmtp` (для postfix) или `pop3,imap` (для dovecot) задаёт порты; `filter = postfix` или `dovecot` выбирает фильтр; `logpath = /var/log/maillog` задаёт путь к журналу; параметры `maxretry`, `bantime`, `findtime` регулируют правила блокировки [2].

6. **Какие действия может выполнять Fail2ban при обнаружении атакующего IP-адреса? Где можно посмотреть описание действий для последующего использования в настройках Fail2ban?**
Fail2ban может блокировать IP-адрес с помощью межсетевого экрана (iptables, firewalld, nftables), отправлять уведомления по электронной почте, записывать события в лог-файл и выполнять произвольные команды. Описание доступных действий находится в каталоге `/etc/fail2ban/action.d/` [2].

7. **Как получить список действующих правил Fail2ban?**
Для получения списка действующих правил используется команда `fail2ban-client status`. Она выводит перечень активных секций (jails), а также их количество.

8. **Как получить статистику заблокированных Fail2ban адресов?**
Для получения статистики по конкретной службе используется команда `fail2ban-client status <имя_jail>` (например, `fail2ban-client status sshd`). В выводе отображается количество текущих и всего заблокированных адресов, а также список забаненных IP (`Banned IP list`). Также информация фиксируется в журнале `/var/log/fail2ban.log` [2].

9. **Как разблокировать IP-адрес?**
Для разблокировки IP-адреса используется команда `fail2ban-client set <имя_jail> unbanip <IP-адрес>`, например: `fail2ban-client set sshd unbanip 192.168.1.30` [2].

# Список литературы

1. Методические указания к лабораторной работе № 16 «Базовая защита от атак типа «brute force»». (дата обращения: 30.11.2026).
2. Настройка и использование Fail2ban // Документация ALT Linux. — URL: https://docs.altlinux.org/ru-RU/alt-server/10.2/html/alt-server/fail2ban.html (дата обращения: 30.11.2026).
