---
## Front matter
lang: ru-RU
title: Отчет по лабораторной работе №16
subtitle: Базовая защита от атак типа «brute force»
author:
  - Виноградова М.А
institute:
  - Российский университет дружбы народов, Москва, Россия
date: 30 ноября 2026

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

Получить навыки работы с программным средством Fail2ban для обеспечения базовой защиты от атак типа «brute force».

# Задание

1. Установите и настройте Fail2ban для отслеживания работы установленных на сервере служб (см. раздел 16.4.1).
2. Проверьте работу Fail2ban посредством попыток несанкционированного доступа с клиента на сервер через SSH (см. раздел 16.4.2).
3. Напишите скрипт для Vagrant, фиксирующий действия по установке и настройке Fail2ban (см. раздел 16.4.3).

# Выполнение лабораторной работы

## Установка пакета fail2ban на сервере

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Установка пакета fail2ban на сервере](/home/mavinogradova/skreens/lbA16/1.png){#fig:001 width=70%}

:::
::::::::::::::

## Запуск службы fail2ban и проверка статуса

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Запуск службы fail2ban и проверка статуса](/home/mavinogradova/skreens/lbA16/2.png){#fig:002 width=70%}

:::
::::::::::::::

## Просмотр журнала событий fail2ban

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Просмотр журнала событий fail2ban](/home/mavinogradova/skreens/lbA16/3.png){#fig:003 width=70%}

:::
::::::::::::::

## Создание файла локальной конфигурации customisation.local

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Создание файла локальной конфигурации customisation.local](/home/mavinogradova/skreens/lbA16/4.png){#fig:004 width=70%}

:::
::::::::::::::

## Настройка времени блокировки и защиты SSH

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Настройка времени блокировки и защиты SSH в customisation.local](/home/mavinogradova/skreens/lbA16/5.png){#fig:005 width=70%}

:::
::::::::::::::

## Журнал событий после перезапуска fail2ban с настройками SSH

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Журнал событий после перезапуска fail2ban с настройками SSH](/home/mavinogradova/skreens/lbA16/6.png){#fig:006 width=70%}

:::
::::::::::::::

## Включение защиты HTTP-сервера

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Включение защиты HTTP-сервера в customisation.local](/home/mavinogradova/skreens/lbA16/7.png){#fig:007 width=70%}

:::
::::::::::::::

## Журнал событий после включения защиты HTTP

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Журнал событий после включения защиты HTTP](/home/mavinogradova/skreens/lbA16/8.png){#fig:008 width=70%}

:::
::::::::::::::

## Включение защиты почтовых служб

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Включение защиты почтовых служб в customisation.local](/home/mavinogradova/skreens/lbA16/9.png){#fig:009 width=70%}

:::
::::::::::::::

## Журнал событий после включения защиты почтовых служб

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Журнал событий после включения защиты почтовых служб](/home/mavinogradova/skreens/lbA16/10.png){#fig:010 width=70%}

:::
::::::::::::::

## Проверка статуса fail2ban и установка maxretry для SSH

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Проверка статуса fail2ban и установка maxretry для SSH](/home/mavinogradova/skreens/lbA16/11.png){#fig:011 width=70%}

:::
::::::::::::::

## Попытка несанкционированного входа с клиента на сервер по SSH

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Попытка несанкционированного входа с клиента на сервер по SSH](/home/mavinogradova/skreens/lbA16/12.png){#fig:012 width=70%}

:::
::::::::::::::

## Проверка статуса SSH и подтверждение блокировки IP клиента

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Проверка статуса SSH и подтверждение блокировки IP клиента](/home/mavinogradova/skreens/lbA16/13.png){#fig:013 width=70%}

:::
::::::::::::::

## Запись в журнале fail2ban.log о блокировке IP клиента

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Запись в журнале fail2ban.log о блокировке IP клиента](/home/mavinogradova/skreens/lbA16/14.png){#fig:014 width=70%}

:::
::::::::::::::

## Разблокировка IP-адреса клиента и проверка статуса

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Разблокировка IP-адреса клиента и проверка статуса](/home/mavinogradova/skreens/lbA16/15.png){#fig:015 width=70%}

:::
::::::::::::::

## Добавление игнорирования IP-адреса клиента

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Добавление игнорирования IP-адреса клиента в customisation.local](/home/mavinogradova/skreens/lbA16/16.png){#fig:016 width=70%}

:::
::::::::::::::

## Журнал событий после перезапуска с настройкой ignoreip

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Журнал событий после перезапуска fail2ban с настройкой ignoreip](/home/mavinogradova/skreens/lbA16/17.png){#fig:017 width=70%}

:::
::::::::::::::

## Запись в журнале fail2ban.log об игнорировании IP клиента

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Запись в журнале fail2ban.log об игнорировании IP клиента](/home/mavinogradova/skreens/lbA16/18.png){#fig:018 width=70%}

:::
::::::::::::::

## Подготовка окружения и создание скрипта protect.sh

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Подготовка окружения и создание скрипта protect.sh на сервере](/home/mavinogradova/skreens/lbA16/19.png){#fig:019 width=70%}

:::
::::::::::::::

## Содержимое скрипта protect.sh для сервера

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Содержимое скрипта protect.sh для сервера](/home/mavinogradova/skreens/lbA16/20.png){#fig:020 width=70%}

:::
::::::::::::::

## Добавление скрипта для сервера в Vagrantfile

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

![Добавление скрипта для сервера в Vagrantfile](/home/mavinogradova/skreens/lbA16/21.png){#fig:021 width=70%}

:::
::::::::::::::

# Выводы

В ходе выполнения лабораторной работы были получены навыки работы с программным средством Fail2ban для обеспечения базовой защиты от атак типа «brute force». Мы установили и настроили Fail2ban на сервере, включив защиту для служб SSH, HTTP и почтовых серверов, а также задав время блокировки и параметры игнорирования. В ходе проверки работы Fail2ban с клиента были совершены попытки несанкционированного доступа по SSH, в результате чего IP-адрес клиента был успешно заблокирован, а затем разблокирован. Настройка `ignoreip` подтвердила свою эффективность: после её применения попытки входа с клиента игнорировались. Все действия были автоматизированы с помощью скрипта Vagrant, что позволяет воспроизводить настройку при развертывании виртуальных машин.
