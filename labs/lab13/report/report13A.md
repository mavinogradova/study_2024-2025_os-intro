---
## Front matter
title: "Отчет по лабораторной работе № 13"
subtitle: "Настройка NFS"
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

Приобретение навыков настройки сервера NFS для удалённого доступа к ресурсам.

# Задание

1. Установите и настройте сервер NFSv4 (см. раздел 13.4.1).
2. Подмонтируйте удалённый ресурс на клиенте (см. раздел 13.4.2).
3. Подключите каталог с контентом веб-сервера к дереву NFS (см. раздел 13.4.3).
4. Подключите каталог для удалённой работы вашего пользователя к дереву NFS (см. раздел 13.4.4).
5. Напишите скрипты для Vagrant, фиксирующие действия по установке и настройке сервера NFSv4 во внутреннем окружении виртуальных машин server и client. Соответствующим образом внесите изменения в Vagrantfile (см. раздел 13.4.5).

# Выполнение лабораторной работы

## Настройка сервера NFSv4

Выполнение работы производится в соответствии с методическими указаниями [1]. На сервере устанавливаем необходимое программное обеспечение: `dnf -y install nfs-utils` (рис. [-@fig:001]).

![Установка пакета nfs-utils на сервере](/home/mavinogradova/skreens/lbA13/1.png){#fig:001 width=70%}

Создаем каталог, который предполагается сделать доступным всем пользователям сети (корень дерева NFS): `mkdir -p /srv/nfs`. В файле `/etc/exports` прописываем подключаемый через NFS общий каталог с доступом только на чтение: `/srv/nfs *(ro)` [2]. Для общего каталога задаем контекст безопасности NFS: `semanage fcontext -a -t nfs_t "/srv/nfs(/.*)?"` и применяем измененную настройку SELinux: `restorecon -vR /srv/nfs`. Запускаем сервер NFS и настраиваем межсетевой экран: `firewall-cmd --add-service=nfs`, `firewall-cmd --add-service=nfs --permanent`, `firewall-cmd --reload` (рис. [-@fig:002]).

![Создание корня NFS, настройка экспорта, SELinux, запуск службы nfs-server и настройка firewalld на сервере](/home/mavinogradova/skreens/lbA13/2.png){#fig:002 width=70%}

На клиенте устанавливаем необходимое для работы NFS программное обеспечение: `dnf -y install nfs-utils` (рис. [-@fig:003]).

![Установка пакета nfs-utils на клиенте](/home/mavinogradova/skreens/lbA13/3.png){#fig:003 width=70%}

На клиенте пробуем посмотреть имеющиеся подмонтированные удаленные ресурсы: `showmount -e server.mavinogradova.net` (рис. [-@fig:004]). При этом происходит: клиент отправляет RPC-запрос на сервер, но получает ошибку `Unable to receive`, так как службы RPC-запросов блокируются межетевым экраном на сервере.

![Проверка экспорта на клиенте (блокировка файрволом)](/home/mavinogradova/skreens/lbA13/4.png){#fig:004 width=70%}

На сервере останавливаем сервис межсетевого экрана: `systemctl stop firewalld.service` (рис. [-@fig:005]).

![Остановка службы firewalld на сервере](/home/mavinogradova/skreens/lbA13/5.png){#fig:005 width=70%}

На клиенте вновь пробуем подключиться к удаленно смонтированному ресурсу: `showmount -e server.mavinogradova.net` (рис. [-@fig:006]). При этом происходит: при выключенном firewalld фильтрация пакетов не производится, поэтому RPC-запросы к `rpcbind` и `mountd` проходят, и клиент получает список экспортированных каталогов [2].

![Успешная проверка экспорта с клиента при выключенном firewalld](/home/mavinogradova/skreens/lbA13/6.png){#fig:006 width=70%}

На сервере запускаем сервис межсетевого экрана: `systemctl start firewalld`. Смотрим, какие службы задействованы при удаленном монтировании: `lsof | grep TCP` (рис. [-@fig:007]) и `lsof | grep UDP` (рис. [-@fig:008]).

![Просмотр TCP-сокетов служб на сервере](/home/mavinogradova/skreens/lbA13/7.png){#fig:007 width=70%}

![Просмотр UDP-сокетов служб на сервере](/home/mavinogradova/skreens/lbA13/8.png){#fig:008 width=70%}

Добавляем службы rpc-bind и mountd в настройки межсетевого экрана на сервере: `firewall-cmd --get-services`, `firewall-cmd --add-service=mountd --add-service=rpc-bind`, `firewall-cmd --add-service=mountd --add-service=rpc-bind --permanent`, `firewall-cmd --reload` [2] (рис. [-@fig:009]).

![Добавление служб mountd и rpc-bind в firewalld](/home/mavinogradova/skreens/lbA13/9.png){#fig:009 width=70%}

На клиенте проверяем подключение удаленного ресурса: `showmount -e server.mavinogradova.net` (рис. [-@fig:010]). Поясняем: теперь при включенном firewalld запрос проходит успешно, так как нужные RPC-службы явно разрешены.

![Успешная проверка экспорта с клиента после добавления служб](/home/mavinogradova/skreens/lbA13/10.png){#fig:010 width=70%}

## Монтирование NFS на клиенте

На клиенте создаем каталог, в который будет монтироваться удаленный ресурс, и подмонтируем дерево NFS: `mkdir -p /mnt/nfs`, `mount server.mavinogradova.net:/srv/nfs /mnt/nfs`. Проверяем, что общий ресурс NFS подключен правильно: `mount` (рис. [-@fig:011]). информация о монтировании удаленного ресурса: в выводе отображается строка, где указан удаленный экспорт `server.mavinogradova.net:/srv/nfs`, локальная точка `/mnt/nfs`, тип файловой системы `nfs4` и опции монтирования.

В конце файла `/etc/fstab` добавляем запись: `server.mavinogradova.net:/srv/nfs /mnt/nfs nfs _netdev 0 0` [2]. синтаксис этой записи: `server.mavinogradova.net:/srv/nfs` — удаленный ресурс, `/mnt/nfs` — точка монтирования, `nfs` — тип ФС, `_netdev` — опция, указывающая системе, что для монтирования нужна сеть, `0 0` — отключение проверок. Проверяем наличие автоматического монтирования удаленных ресурсов при запуске ОС: `systemctl status remote-fs.target`. Перезапускаем клиента и убеждаемся, что удаленный ресурс подключается автоматически (рис. [-@fig:011]).

![Монтирование NFS на клиенте, настройка fstab, перезагрузка и проверка автомонтирования](/home/mavinogradova/skreens/lbA13/11.png){#fig:011 width=70%}

## Подключение каталогов к дереву NFS

На сервере создаем общий каталог, в который затем будет подмонтирован каталог с контентом веб-сервера: `mkdir -p /srv/nfs/www`. Подмонтируем каталог web-сервера: `mount -o bind /var/www/ /srv/nfs/www/`. На сервере проверяем, что отображается в каталоге `/srv/nfs` (рис. [-@fig:012]).

![Создание каталога /srv/nfs/www, bind-монтирование и проверка на сервере](/home/mavinogradova/skreens/lbA13/12.png){#fig:012 width=70%}

На клиенте смотрим, что отображается в каталоге `/mnt/nfs` (рис. [-@fig:013]).

![Проверка каталога /mnt/nfs на клиенте](/home/mavinogradova/skreens/lbA13/13.png){#fig:013 width=70%}

На сервере в файле `/etc/exports` добавляем экспорт каталога веб-сервера с удаленного ресурса: `/srv/nfs/www 192.168.0.0/16(rw)`. Экспортируем все каталоги, упомянутые в файле `/etc/exports`: `exportfs -r` [2] (рис. [-@fig:014]).

![Добавление экспорта и применение изменений](/home/mavinogradova/skreens/lbA13/14.png){#fig:014 width=70%}

На клиенте проверяем каталог `/mnt/nfs` (рис. [-@fig:015]).

![Проверка каталога /mnt/nfs/www на клиенте](/home/mavinogradova/skreens/lbA13/15.png){#fig:015 width=70%}

На сервере в конце файла `/etc/fstab` добавляем запись: `/var/www /srv/nfs/www none bind 0 0`. Повторно экспортируем каталоги, указанные в файле `/etc/exports`: `exportfs -r` (рис. [-@fig:016]).

![Добавление записи в fstab и повторный экспорт](/home/mavinogradova/skreens/lbA13/16.png){#fig:016 width=70%}

На клиенте проверяем каталог `/mnt/nfs` (рис. [-@fig:017]).

![Финальная проверка каталога www на клиенте](/home/mavinogradova/skreens/lbA13/17.png){#fig:017 width=70%}

## Подключение каталогов для работы пользователей

На сервере под пользователем mavinogradova в его домашнем каталоге создаем каталог common с полными правами доступа только для этого пользователя, а в нем файл `mavinogradova@server.txt`: `mkdir -p -m 700 ~/common`, `cd ~/common`, `touch mavinogradova@server.txt`. Создаем общий каталог для работы пользователя по сети: `mkdir -p /srv/nfs/home/mavinogradova`. Подмонтируем каталог common пользователя в NFS: `mount -o bind /home/mavinogradova/common /srv/nfs/home/mavinogradova`. Права доступа установленные на этот каталог: права `700` (drwx------), полный доступ только у владельца. Подключаем каталог пользователя в файле `/etc/exports` и вносим изменения в `/etc/fstab`, повторно экспортируем (рис. [-@fig:018]).

![Создание каталогов, bind-монтирование, настройка exports и fstab](/home/mavinogradova/skreens/lbA13/18.png){#fig:018 width=70%}

На клиенте проверяем каталог `/mnt/nfs` (рис. [-@fig:019]).

![Проверка каталогов на клиенте](/home/mavinogradova/skreens/lbA13/19.png){#fig:019 width=70%}

На клиенте под пользователем mavinogradova переходим в каталог `/mnt/nfs/home/mavinogradova` и пробуем создать в нем файл `mavinogradova@client.txt`. Пробуем проделать это под пользователем root (рис. [-@fig:020]). Пояснение: от пользователя файл создается, от root получаем отказ (`Permission denied`), так как срабатывает механизм `root_squash` — root превращается в nobody и не имеет прав на каталог `700` [2].

![Создание файла от пользователя и отказ для root](/home/mavinogradova/skreens/lbA13/20.png){#fig:020 width=70%}

На сервере смотрим, появились ли изменения в каталоге пользователя `/home/mavinogradova/common` (рис. [-@fig:021]).

![Проверка появления файла на сервере](/home/mavinogradova/skreens/lbA13/21.png){#fig:021 width=70%}

## Внесение изменений в настройки внутреннего окружения виртуальных машин

На виртуальной машине server переходим в каталог для внесения изменений в настройки внутреннего окружения `/vagrant/provision/server/`, создаем в нем каталог nfs, в который помещаем в соответствующие подкаталоги конфигурационные файлы. Создаем исполняемый файл `nfs.sh` (рис. [-@fig:022]).

![Подготовка окружения и создание скрипта на сервере](/home/mavinogradova/skreens/lbA13/22.png){#fig:022 width=70%}

Открыв его на редактирование, прописываем скрипт (рис. [-@fig:023]).

![Содержимое скрипта nfs.sh для сервера](/home/mavinogradova/skreens/lbA13/23.png){#fig:023 width=70%}

На виртуальной машине client переходим в каталог для внесения изменений в настройки внутреннего окружения `/vagrant/provision/client/`, создаем исполняемый файл `nfs.sh` и прописываем в нем скрипт (рис. [-@fig:024]).

![Создание скрипта на клиенте](/home/mavinogradova/skreens/lbA13/24.png){#fig:024 width=70%}

![Содержимое скрипта nfs.sh для клиента](/home/mavinogradova/skreens/lbA13/25.png){#fig:025 width=70%}

Для отработки созданных скриптов во время загрузки виртуальных машин server и client в конфигурационном файле Vagrantfile добавляем в соответствующих разделах конфигураций для сервера (рис. [-@fig:026]) и клиента (рис. [-@fig:027]).

![Добавление скрипта для сервера в Vagrantfile](/home/mavinogradova/skreens/lbA13/26.png){#fig:026 width=70%}

![Добавление скрипта для клиента в Vagrantfile](/home/mavinogradova/skreens/lbA13/27.png){#fig:027 width=70%}

# Выводы

В ходе выполнения лабораторной работы были приобретены навыки настройки сервера NFS для удалённого доступа к ресурсам. Мы настроили сервер NFSv4, организовали экспорт каталогов, настроили SELinux и межсетевой экран. На клиенте было выполнено монтирование удалённого ресурса, проверено автоматическое монтирование через `/etc/fstab`. Также мы подключили каталог веб-сервера и домашний каталог пользователя к дереву NFS, проверив работу механизма `root_squash`. Все действия были автоматизированы с помощью скриптов Vagrant.

# Ответы на контрольные вопросы

1. **Как называется файл конфигурации, содержащий общие ресурсы NFS?**
Файл конфигурации общих ресурсов NFS — `/etc/exports` [2].

2. **Какие порты должны быть открыты в брандмауэре, чтобы обеспечить полный доступ к серверу NFS?**
Для полного доступа к серверу NFS в firewalld нужно открыть сервисы `nfs` (порт 2049), `mountd` и `rpc-bind` (порт 111) [2].

3. **Какую опцию следует использовать в /etc/fstab, чтобы убедиться, что общие ресурсы NFS могут быть установлены автоматически при перезагрузке?**
В `/etc/fstab` для автоматического монтирования при загрузке используется опция `_netdev` (монтировать после поднятия сети), например: `server.mavinogradova.net:/srv/nfs /mnt/nfs nfs _netdev 0 0` [2].

# Список литературы

1. Методические указания к лабораторной работе № 13 «Настройка NFS». (дата обращения: 23.11.2026).
2. Network File System (NFS) Server // Rocky Linux Documentation. — URL: https://docs.rockylinux.org/guides/file_sharing/nfsserver/ (дата обращения: 23.11.2026).
