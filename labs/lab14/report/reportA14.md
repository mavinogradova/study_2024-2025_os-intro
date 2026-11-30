---
## Front matter
title: "Отчет по лабораторной работе № 14"
subtitle: "Настройка файловых служб Samba"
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

Приобретение навыков настройки доступа групп пользователей к общим ресурсам по протоколу SMB.

# Задание

1. Установите и настройте сервер Samba (см. раздел 14.4.1).
2. Настройте на клиенте доступ к разделяемым ресурсам (см. раздел 14.4.2).
3. Напишите скрипты для Vagrant, фиксирующие действия по установке и настройке сервера Samba для доступа к разделяемым ресурсам во внутреннем окружении виртуальных машин server и client. Соответствующим образом необходимо внести изменения в Vagrantfile (см. раздел 14.4.3).

# Выполнение лабораторной работы

## Настройка сервера Samba

Выполнение работы производится в соответствии с методическими указаниями [1]. На сервере устанавливаем необходимые пакеты: `sudo dnf -y install samba samba-client cifs-utils` (рис. [-@fig:001]).

![Установка пакетов samba, samba-client и cifs-utils на сервере](/home/mavinogradova/skreens/lbA14/1.png){#fig:001 width=70%}

Создаем группу `sambagroup` для пользователей, которые будут работать с Samba-сервером, и присваиваем ей GID 1010: `sudo groupadd -g 1010 sambagroup`. Добавляем нашего пользователя в эту группу: `sudo usermod -aG sambagroup mavinogradova`. Для применения изменений используем команду `newgrp sambagroup` и проверяем `id`. Создаем общий каталог: `sudo mkdir -p /srv/sambashare` (рис. [-@fig:002]).

![Создание группы sambagroup, добавление пользователя и создание каталога /srv/sambashare](/home/mavinogradova/skreens/lbA14/2.png){#fig:002 width=70%}

В файле конфигурации `/etc/samba/smb.conf` изменяем параметр рабочей группы на `MAVINOGradova-NET` и в конце файла добавляем раздел с описанием общего доступа к разделяемому ресурсу `/srv/sambashare` [2] (рис. [-@fig:003]).

![Редактирование файла /etc/samba/smb.conf на сервере](/home/mavinogradova/skreens/lbA14/3.png){#fig:003 width=70%}

Убеждаемся, что не сделали синтаксических ошибок в файле `smb.conf`, используя команду `sudo testparm` (рис. [-@fig:004]).

![Проверка синтаксиса конфигурации smb.conf с помощью testparm](/home/mavinogradova/skreens/lbA14/4.png){#fig:004 width=70%}

Запускаем демон Samba и смотрим его статус: `sudo systemctl start smb`, `sudo systemctl enable smb`, `sudo systemctl status smb --no-pager` (рис. [-@fig:005]).

![Запуск и проверка статуса службы smb](/home/mavinogradova/skreens/lbA14/5.png){#fig:005 width=70%}

Для проверки наличия общего доступа подключаемся к серверу с помощью `smbclient -L //server` (при запросе пароля нажимаем Enter для работы под анонимным пользователем) (рис. [-@fig:006]).

![Проверка общего доступа с сервера под анонимным пользователем](/home/mavinogradova/skreens/lbA14/6.png){#fig:006 width=70%}

Смотрим файл конфигурации межсетевого экрана для Samba: `less /usr/lib/firewalld/services/samba.xml` (рис. [-@fig:007]).

![Просмотр файла конфигурации межсетевого экрана для Samba](/home/mavinogradova/skreens/lbA14/7.png){#fig:007 width=70%}

Настраиваем межсетевой экран: `sudo firewall-cmd --add-service=samba`, `sudo firewall-cmd --add-service=samba --permanent`, `sudo firewall-cmd --reload` [2]. Настраиваем права доступа для каталога с разделяемым ресурсом: `sudo chgrp sambagroup /srv/sambashare`, `sudo chmod g=rwx /srv/sambashare`. Проверяем контекст безопасности SELinux и настраиваем его для каталога: `sudo semanage fcontext -a -t samba_share_t "/srv/sambashare(.*)?"`, `sudo restorecon -vR /srv/sambashare`, после чего проверяем изменения (рис. [-@fig:008]).

![Настройка межсетевого экрана, прав доступа и контекста SELinux](/home/mavinogradova/skreens/lbA14/8.png){#fig:008 width=70%}

Разрешаем экспортировать разделяемые ресурсы для чтения и записи: `sudo setsebool samba_export_all_rw 1`, `sudo setsebool samba_export_all_rw 1 -P`. Смотрим UID и группы, создаем файл на разделяемом ресурсе от нашего пользователя: `touch mavinogradova@server.txt`. Добавляем нашего пользователя в базу пользователей Samba: `sudo smbpasswd -L -a mavinogradova` (рис. [-@fig:009]).

![Настройка SELinux, создание файла и добавление пользователя в базу Samba](/home/mavinogradova/skreens/lbA14/9.png){#fig:009 width=70%}

## Монтирование файловой системы Samba на клиенте

На клиенте устанавливаем необходимые пакеты: `sudo dnf -y install samba-client cifs-utils` (рис. [-@fig:010]).

![Установка пакетов samba-client и cifs-utils на клиенте](/home/mavinogradova/skreens/lbA14/10.png){#fig:010 width=70%}

Смотрим файл конфигурации межсетевого экрана для клиента Samba: `less /usr/lib/firewalld/services/samba-client.xml` (рис. [-@fig:011]).

![Просмотр файла конфигурации межсетевого экрана для клиента Samba](/home/mavinogradova/skreens/lbA14/11.png){#fig:011 width=70%}

Настраиваем межсетевой экран на клиенте: `sudo firewall-cmd --add-service=samba-client`, `sudo firewall-cmd --add-service=samba-client --permanent`, `sudo firewall-cmd --reload` [2]. Создаем группу `sambagroup` и добавляем в неё пользователя: `sudo groupadd -g 1010 sambagroup`, `sudo usermod -aG sambagroup mavinogradova`. Применяем изменения через `newgrp` и проверяем (рис. [-@fig:012]).

![Настройка межсетевого экрана и создание группы на клиенте](/home/mavinogradova/skreens/lbA14/12.png){#fig:012 width=70%}

В файле конфигурации `/etc/samba/smb.conf` на клиенте изменяем параметр рабочей группы на `MAVINOGradova-NET` (рис. [-@fig:013]).

![Редактирование файла /etc/samba/smb.conf на клиенте](/home/mavinogradova/skreens/lbA14/13.png){#fig:013 width=70%}

Для проверки наличия общего доступа подключаемся с клиента к серверу с помощью `smbclient -L //server`. В отчете указываем, что просматриваем ресурсы под анонимной учетной записью (рис. [-@fig:014]).

![Проверка общего доступа с клиента под анонимной учетной записью](/home/mavinogradova/skreens/lbA14/14.png){#fig:014 width=70%}

Подключаемся к серверу с помощью `smbclient` под учетной записью нашего пользователя: `smbclient -L //server -U mavinogradova`. В отчете указываем, что просматриваем ресурсы под учетной записью `mavinogradova` (рис. [-@fig:015]).

![Проверка общего доступа с клиента под учетной записью mavinogradova](/home/mavinogradova/skreens/lbA14/15.png){#fig:015 width=70%}

Создаем точку монтирования: `sudo mkdir /mnt/samba`. Получаем доступ к общему ресурсу с помощью `mount`: `sudo mount -o username=mavinogradova,user,rw,uid=mavinogradova,gid=sambagroup //server/sambashare /mnt/samba` [2]. Проверяем, что можем записывать файлы: `cd /mnt/samba` и `touch mavinogradova@client.txt`. Отмонтируем каталог: `sudo umount /mnt/samba`. Для настройки работы с Samba с помощью файла учетных данных создаем файл `/etc/samba/smbusers`: `sudo touch /etc/samba/smbusers`, `sudo chmod 600 /etc/samba/smbusers` (рис. [-@fig:016]).

![Монтирование ресурса, проверка записи и создание файла smbusers](/home/mavinogradova/skreens/lbA14/16.png){#fig:016 width=70%}

В файл `/etc/samba/smbusers` записываем логин и пароль в требуемом формате (рис. [-@fig:017]).

![Заполнение файла /etc/samba/smbusers](/home/mavinogradova/skreens/lbA14/17.png){#fig:017 width=70%}

В файле `/etc/fstab` на клиенте добавляем строку для монтирования: `//server/sambashare /mnt/samba cifs user,rw,uid=mavinogradova,gid=sambagroup,credentials=/etc/samba/smbusers,_netdev 0 0` [2]. Подмонтируем общий ресурс: `sudo mount -a`. Проверяем монтирование и наличие файлов (рис. [-@fig:018]).

![Добавление записи в fstab и автоматическое монтирование](/home/mavinogradova/skreens/lbA14/18.png){#fig:018 width=70%}

Убедившись, что ресурс монтируется, перезагружаем клиента (`sudo reboot`) для проверки, что ресурс монтируется и после перезагрузки, а у пользователя есть доступ к разделяемым ресурсам. Проверяем монтирование и пробуем создать новый файл (рис. [-@fig:019]).

![Проверка автоматического монтирования после перезагрузки клиента](/home/mavinogradova/skreens/lbA14/19.png){#fig:019 width=70%}

## Внесение изменений в настройки внутреннего окружения виртуальных машин

На виртуальной машине server переходим в каталог для внесения изменений в настройки внутреннего окружения `/vagrant/provision/server/`, создаем в нём каталог `smb`, в который помещаем конфигурационные файлы. Создаем исполняемый файл `smb.sh` (рис. [-@fig:020]).

![Подготовка окружения и создание скрипта на сервере](/home/mavinogradova/skreens/lbA14/20.png){#fig:020 width=70%}

Открыв файл `smb.sh` на редактирование, прописываем в нём скрипт для установки и настройки сервера Samba (рис. [-@fig:021]).

![Содержимое скрипта smb.sh для сервера](/home/mavinogradova/skreens/lbA14/21.png){#fig:021 width=70%}

На виртуальной машине client переходим в каталог `/vagrant/provision/client/`, создаем в нём каталог `smb` с конфигурационными файлами и исполняемый файл `smb.sh` (рис. [-@fig:022]).

![Подготовка окружения и создание скрипта на клиенте](/home/mavinogradova/skreens/lbA14/22.png){#fig:022 width=70%}

Открыв файл `smb.sh` на редактирование, прописываем в нём скрипт для настройки клиента Samba (рис. [-@fig:023]).

![Содержимое скрипта smb.sh для клиента](/home/mavinogradova/skreens/lbA14/23.png){#fig:023 width=70%}

Для отработки созданных скриптов во время загрузки виртуальных машин server и client в конфигурационном файле `Vagrantfile` добавляем в соответствующих разделах конфигураций для сервера (рис. [-@fig:024]) и клиента (рис. [-@fig:025]).

![Добавление скрипта для сервера в Vagrantfile](/home/mavinogradova/skreens/lbA14/24.png){#fig:024 width=70%}

![Добавление скрипта для клиента в Vagrantfile](/home/mavinogradova/skreens/lbA14/25.png){#fig:025 width=70%}

# Выводы

В ходе выполнения лабораторной работы были приобретены навыки настройки доступа групп пользователей к общим ресурсам по протоколу SMB. Мы установили и настроили сервер Samba, создали группу и разделяемый каталог, изменили конфигурационный файл `smb.conf` и настроили SELinux, а также параметры межсетевого экрана. На клиенте было выполнено успешное подключение к серверу, ручное и автоматическое монтирование файловой системы CIFS с использованием файла учетных данных, проверена возможность записи файлов в общий каталог. Все действия были автоматизированы с помощью скриптов Vagrant.

# Ответы на контрольные вопросы

1. **Какова минимальная конфигурация для smb.conf для создания общего ресурса, который предоставляет доступ к каталогу /data?**
Для предоставления доступа к каталогу `/data` минимальная конфигурация в `smb.conf` будет выглядеть так:
```ini
[data]
    path = /data
```

2. **Как настроить общий ресурс, который даёт доступ на запись всем пользователям, имеющим права на запись в файловой системе Linux?**
Чтобы дать доступ на запись всем пользователям, имеющим соответствующие права в Linux, нужно добавить параметр `writeable = yes` (или `read only = no`), при этом не ограничивая доступ через `write list` или `valid users` [2]. Конфигурация будет иметь вид:
```ini
[data]
    path = /data
    writeable = yes
```

3. **Как ограничить доступ на запись к ресурсу только членам определённой группы?**
Для ограничения доступа на запись только членам определенной группы используется параметр `write list` с указанием имени группы через символ `@`:
```ini
[data]
    path = /data
    write list = @groupname
```

4. **Какой переключатель SELinux нужно использовать, чтобы позволить пользователям получать доступ к домашним каталогам на сервере через SMB?**
Для этого используется логический переключатель `samba_enable_home_dirs`:
```bash
setsebool -P samba_enable_home_dirs on
```

5. **Как ограничить доступ к определённому ресурсу только узлам из сети 192.168.10.0/24?**
Для ограничения доступа по IP-адресу или подсети используется параметр `hosts allow`:
```ini
[data]
    path = /data
    hosts allow = 192.168.10.0/24
```

6. **Какую команду можно использовать, чтобы отобразить список всех пользователей Samba на сервере?**
Для отображения списка пользователей базы данных Samba используется утилита `pdbedit` с ключом `-L`:
```bash
sudo pdbedit -L
```

7. **Что нужно сделать пользователю для доступа к ресурсу, который настроен как многопользовательский ресурс?**
Пользователю необходимо подключиться к общему ресурсу с использованием своих учетных данных (логина и пароля Samba) при монтировании, чтобы ядро CIFS могло зафиксировать его сессию (multiuser mount). Чаще всего для этого используется опция `multiuser` при монтировании, а также утилита `cifscreds` для кэширования учетных данных в сессии.

8. **Как установить общий ресурс Samba в качестве многопользовательской учётной записи, где пользователь alice используется как минимальная учётная запись пользователя?**
Необходимо смонтировать ресурс с опцией `multiuser` и указать `alice` в качестве базового пользователя (через опцию `username=alice`). Пример команды монтирования:
```bash
sudo mount -t cifs -o multiuser,username=alice,uid=1000,gid=1000 //server/share /mnt/share
```

9. **Как можно запретить пользователям просматривать учётные данные монтирования Samba в файле /etc/fstab?**
Для этого учетные данные выносят в отдельный файл (например, `/etc/samba/smbusers` или `/etc/samba/credentials`) и ограничивают права доступа к нему (`chmod 600`), после чего ссылаются на него в `/etc/fstab` через опцию `credentials=/путь/к/файлу`. Сам файл fstab при этом не содержит паролей [2].

10. **Какая команда позволяет перечислить все экспортируемые ресурсы Samba, доступные на определённом сервере?**
Для перечисления доступных ресурсов используется утилита `smbclient` с ключом `-L` и указанием имени сервера:
```bash
smbclient -L //server
```

# Список литературы

1. Методические указания к лабораторной работе № 14 «Настройка файловых служб Samba». (дата обращения: 24.11.2026).
2. Поддержка сетевых протоколов (Samba) // Документация ALT Linux. — URL: https://docs.altlinux.org/ru-RU/alt-workstation/11.0/html/alt-workstation/protocol.html#smb (дата обращения: 24.11.2026).
