---
## Front matter
lang: ru-RU
title: Отчет по лабораторной работе №14
subtitle: Настройка файловых служб Samba
author:
  - Виноградова М.А
institute:
  - Российский университет дружбы народов, Москва, Россия
date: 24 ноября 2026

## i18n babel
babel-lang: russian
babel-otherlangs: english

## Formatting pdf
toc: false
toc-title: Содержание
slide_level: 2
aspectratio: 169
section-titles: true
theme: metropolis
header-includes:
 - \metroset{progressbar=frametitle,sectionpage=progressbar,numbering=fraction}
---

# Информация

## Докладчик

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

  * Виноградова Мария Андреевна
  * студентка НПИбд-02-24
  * номер студ. билета 1132240691
  * Российский университет дружбы народов
  * [1132240691@rudn.ru](mailto:1132240691@rudn.ru)
  * <https://github.com/mavinogradova/study_2026-2027>

:::
::::::::::::::

# Цель работы

Приобретение навыков настройки доступа групп пользователей к общим ресурсам по протоколу SMB.

# Задание

1. Установите и настройте сервер Samba (см. раздел 14.4.1).
2. Настройте на клиенте доступ к разделяемым ресурсам (см. раздел 14.4.2).
3. Напишите скрипты для Vagrant, фиксирующие действия по установке и настройке сервера Samba для доступа к разделяемым ресурсам во внутреннем окружении виртуальных машин server и client.

# Выполнение лабораторной работы

## Установка пакетов Samba на сервере

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Установка пакетов samba, samba-client и cifs-utils на сервере](/home/mavinogradova/skreens/lbA14/1.png){#fig:001 width=70%}

:::
::::::::::::::

## Создание группы и каталога

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Создание группы sambagroup, добавление пользователя и создание каталога /srv/sambashare](/home/mavinogradova/skreens/lbA14/2.png){#fig:002 width=70%}

:::
::::::::::::::

## Редактирование smb.conf на сервере

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Редактирование файла /etc/samba/smb.conf на сервере](/home/mavinogradova/skreens/lbA14/3.png){#fig:003 width=70%}

:::
::::::::::::::

## Проверка конфигурации (testparm)

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Проверка синтаксиса конфигурации smb.conf с помощью testparm](/home/mavinogradova/skreens/lbA14/4.png){#fig:004 width=70%}

:::
::::::::::::::

## Запуск и статус службы Samba

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Запуск и проверка статуса службы smb](/home/mavinogradova/skreens/lbA14/5.png){#fig:005 width=70%}

:::
::::::::::::::

## Проверка доступа (анонимно, сервер)

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Проверка общего доступа с сервера под анонимным пользователем](/home/mavinogradova/skreens/lbA14/6.png){#fig:006 width=70%}

:::
::::::::::::::

## Просмотр конфигурации firewalld (сервер)

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Просмотр файла конфигурации межсетевого экрана для Samba](/home/mavinogradova/skreens/lbA14/7.png){#fig:007 width=70%}

:::
::::::::::::::

## Настройка firewalld и SELinux

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Настройка межсетевого экрана, прав доступа и контекста SELinux](/home/mavinogradova/skreens/lbA14/8.png){#fig:008 width=70%}

:::
::::::::::::::

## Настройка SELinux и базы пользователей

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Настройка SELinux, создание файла и добавление пользователя в базу Samba](/home/mavinogradova/skreens/lbA14/9.png){#fig:009 width=70%}

:::
::::::::::::::

## Установка пакетов на клиенте

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Установка пакетов samba-client и cifs-utils на клиенте](/home/mavinogradova/skreens/lbA14/10.png){#fig:010 width=70%}

:::
::::::::::::::

## Просмотр конфигурации firewalld (клиент)

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Просмотр файла конфигурации межсетевого экрана для клиента Samba](/home/mavinogradova/skreens/lbA14/11.png){#fig:011 width=70%}

:::
::::::::::::::

## Настройка firewalld и группы на клиенте

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Настройка межсетевого экрана и создание группы на клиенте](/home/mavinogradova/skreens/lbA14/12.png){#fig:012 width=70%}

:::
::::::::::::::

## Редактирование smb.conf на клиенте

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Редактирование файла /etc/samba/smb.conf на клиенте](/home/mavinogradova/skreens/lbA14/13.png){#fig:013 width=70%}

:::
::::::::::::::

## Проверка доступа (анонимно, клиент)

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Проверка общего доступа с клиента под анонимной учетной записью](/home/mavinogradova/skreens/lbA14/14.png){#fig:014 width=70%}

:::
::::::::::::::

## Проверка доступа (пользователь mavinogradova)

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Проверка общего доступа с клиента под учетной записью mavinogradova](/home/mavinogradova/skreens/lbA14/15.png){#fig:015 width=70%}

:::
::::::::::::::

## Монтирование ресурса на клиенте

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Монтирование ресурса, проверка записи и создание файла smbusers](/home/mavinogradova/skreens/lbA14/16.png){#fig:016 width=70%}

:::
::::::::::::::

## Настройка файла smbusers

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Заполнение файла /etc/samba/smbusers](/home/mavinogradova/skreens/lbA14/17.png){#fig:017 width=70%}

:::
::::::::::::::

## Автоматическое монтирование через fstab

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Добавление записи в fstab и автоматическое монтирование](/home/mavinogradova/skreens/lbA14/18.png){#fig:018 width=70%}

:::
::::::::::::::

## Проверка монтирования после перезагрузки

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Проверка автоматического монтирования после перезагрузки клиента](/home/mavinogradova/skreens/lbA14/19.png){#fig:019 width=70%}

:::
::::::::::::::

## Подготовка провижининга сервера

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Подготовка окружения и создание скрипта на сервере](/home/mavinogradova/skreens/lbA14/20.png){#fig:020 width=70%}

:::
::::::::::::::

## Скрипт smb.sh для сервера

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Содержимое скрипта smb.sh для сервера](/home/mavinogradova/skreens/lbA14/21.png){#fig:021 width=70%}

:::
::::::::::::::

## Подготовка провижининга клиента

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Подготовка окружения и создание скрипта на клиенте](/home/mavinogradova/skreens/lbA14/22.png){#fig:022 width=70%}

:::
::::::::::::::

## Скрипт smb.sh для клиента

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Содержимое скрипта smb.sh для клиента](/home/mavinogradova/skreens/lbA14/23.png){#fig:023 width=70%}

:::
::::::::::::::

## Vagrantfile (сервер) + (клиент)

:::::::::::::: {.columns align=center}
::: {.column width="45%"}

![Добавление скрипта для сервера в Vagrantfile](/home/mavinogradova/skreens/lbA14/24.png){#fig:024 width=100%}

:::
::: {.column width="45%"}

![Добавление скрипта для клиента в Vagrantfile](/home/mavinogradova/skreens/lbA14/25.png){#fig:025 width=100%}

:::
::::::::::::::

# Выводы

В ходе выполнения лабораторной работы были приобретены навыки настройки доступа групп пользователей к общим ресурсам по протоколу SMB. Мы установили и настроили сервер Samba, создали группу и разделяемый каталог, изменили конфигурационный файл `smb.conf` и настроили SELinux, а также параметры межсетевого экрана. На клиенте было выполнено успешное подключение к серверу, ручное и автоматическое монтирование файловой системы CIFS с использованием файла учетных данных, проверена возможность записи файлов в общий каталог. Все действия были автоматизированы с помощью скриптов Vagrant.
