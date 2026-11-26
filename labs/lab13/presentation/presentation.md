---
## Front matter
lang: ru-RU
title: Отчет по лабораторной работе №13
subtitle: Настройка NFS
author:
  - Виноградова М.А
institute:
  - Российский университет дружбы народов, Москва, Россия
date: 23 ноября 2026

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

Приобретение навыков настройки сервера NFS для удалённого доступа к ресурсам.

# Задание

1. Установите и настройте сервер NFSv4 (см. раздел 13.4.1).
2. Подмонтируйте удалённый ресурс на клиенте (см. раздел 13.4.2).
3. Подключите каталог с контентом веб-сервера к дереву NFS (см. раздел 13.4.3).
4. Подключите каталог для удалённой работы вашего пользователя к дереву NFS (см. раздел 13.4.4).
5. Напишите скрипты для Vagrant, фиксирующие действия по установке и настройке сервера NFSv4 во внутреннем окружении виртуальных машин server и client.

# Выполнение лабораторной работы

## Установка пакета NFS на сервере

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Установка пакета nfs-utils на сервере](/home/mavinogradova/skreens/lbA13/1.png){#fig:001 width=70%}

:::
::::::::::::::

## Настройка экспорта и SELinux на сервере

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Создание корня NFS, настройка экспорта, SELinux, запуск службы и firewalld](/home/mavinogradova/skreens/lbA13/2.png){#fig:002 width=70%}

:::
::::::::::::::

## Установка пакета NFS на клиенте

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Установка пакета nfs-utils на клиенте](/home/mavinogradova/skreens/lbA13/3.png){#fig:003 width=70%}

:::
::::::::::::::

## Проверка экспорта (блокировка файрволом)

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Проверка экспорта на клиенте: ошибка блокировки](/home/mavinogradova/skreens/lbA13/4.png){#fig:004 width=70%}

:::
::::::::::::::

## Остановка межсетевого экрана на сервере

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Остановка службы firewalld на сервере](/home/mavinogradova/skreens/lbA13/5.png){#fig:005 width=70%}

:::
::::::::::::::

## Проверка экспорта при выключенном firewalld

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Успешная проверка экспорта с клиента](/home/mavinogradova/skreens/lbA13/6.png){#fig:006 width=70%}

:::
::::::::::::::

## Анализ TCP-сокетов на сервере

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Просмотр TCP-сокетов служб на сервере](/home/mavinogradova/skreens/lbA13/7.png){#fig:007 width=70%}

:::
::::::::::::::

## Анализ UDP-сокетов на сервере

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Просмотр UDP-сокетов служб на сервере](/home/mavinogradova/skreens/lbA13/8.png){#fig:008 width=70%}

:::
::::::::::::::

## Добавление служб в firewalld

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Добавление служб mountd и rpc-bind в firewalld](/home/mavinogradova/skreens/lbA13/9.png){#fig:009 width=70%}

:::
::::::::::::::

## Проверка экспорта после настройки firewalld

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Успешная проверка экспорта после добавления служб](/home/mavinogradova/skreens/lbA13/10.png){#fig:010 width=70%}

:::
::::::::::::::

## Монтирование NFS на клиенте

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Монтирование NFS на клиенте и проверка автомонтирования](/home/mavinogradova/skreens/lbA13/11.png){#fig:011 width=70%}

:::
::::::::::::::

## Создание каталога веб-сервера

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Создание каталога /srv/nfs/www и bind-монтирование](/home/mavinogradova/skreens/lbA13/12.png){#fig:012 width=70%}

:::
::::::::::::::

## Проверка каталога на клиенте

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Проверка каталога /mnt/nfs на клиенте](/home/mavinogradova/skreens/lbA13/13.png){#fig:013 width=70%}

:::
::::::::::::::

## Экспорт каталога веб-сервера

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Добавление экспорта и применение изменений](/home/mavinogradova/skreens/lbA13/14.png){#fig:014 width=70%}

:::
::::::::::::::

## Проверка каталога www на клиенте

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Проверка каталога /mnt/nfs/www на клиенте](/home/mavinogradova/skreens/lbA13/15.png){#fig:015 width=70%}

:::
::::::::::::::

## Настройка автоматического монтирования

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Добавление записи в fstab и повторный экспорт](/home/mavinogradova/skreens/lbA13/16.png){#fig:016 width=70%}

:::
::::::::::::::

## Финальная проверка каталога на клиенте

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Финальная проверка каталога www на клиенте](/home/mavinogradova/skreens/lbA13/17.png){#fig:017 width=70%}

:::
::::::::::::::

## Настройка каталогов пользователя на сервере

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Создание каталогов, bind-монтирование, настройка exports и fstab](/home/mavinogradova/skreens/lbA13/18.png){#fig:018 width=70%}

:::
::::::::::::::

## Проверка каталогов на клиенте

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Проверка каталогов /mnt/nfs и /home на клиенте](/home/mavinogradova/skreens/lbA13/19.png){#fig:019 width=70%}

:::
::::::::::::::

## Проверка механизма root_squash

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Создание файла от пользователя и отказ для root](/home/mavinogradova/skreens/lbA13/20.png){#fig:020 width=70%}

:::
::::::::::::::

## Проверка изменений на сервере

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Проверка появления файла на сервере](/home/mavinogradova/skreens/lbA13/21.png){#fig:021 width=70%}

:::
::::::::::::::

## Подготовка провижининга сервера

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Подготовка окружения и создание скрипта на сервере](/home/mavinogradova/skreens/lbA13/22.png){#fig:022 width=70%}

:::
::::::::::::::

## Скрипт nfs.sh для сервера

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Содержимое скрипта nfs.sh для сервера](/home/mavinogradova/skreens/lbA13/23.png){#fig:023 width=70%}

:::
::::::::::::::

## Подготовка провижининга клиента

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Создание скрипта на клиенте](/home/mavinogradova/skreens/lbA13/24.png){#fig:024 width=70%}

:::
::::::::::::::

## Скрипт nfs.sh для клиента

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Содержимое скрипта nfs.sh для клиента](/home/mavinogradova/skreens/lbA13/25.png){#fig:025 width=70%}

:::
::::::::::::::

## Vagrantfile (сервер)

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Добавление скрипта для сервера в Vagrantfile](/home/mavinogradova/skreens/lbA13/26.png){#fig:026 width=70%}

:::
::::::::::::::

## Vagrantfile (клиент)

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Добавление скрипта для клиента в Vagrantfile](/home/mavinogradova/skreens/lbA13/27.png){#fig:027 width=70%}

:::
::::::::::::::

# Выводы

В ходе выполнения лабораторной работы были приобретены навыки настройки сервера NFS для удалённого доступа к ресурсам. Мы настроили сервер NFSv4, организовали экспорт каталогов, настроили SELinux и межсетевой экран. На клиенте было выполнено монтирование удалённого ресурса, проверено автоматическое монтирование через `/etc/fstab`. Также мы подключили каталог веб-сервера и домашний каталог пользователя к дереву NFS, проверив работу механизма `root_squash`. Все действия были автоматизированы с помощью скриптов Vagrant.
