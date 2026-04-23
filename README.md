# Отправка запросов в Telegram-боты через Deskgram 2

Модуль работы с запросами в Telegram-боты в Deskgram 2 помогает загружать список ботов, настраивать действия по постам, управлять лимитами и запускать отдельный execution-маршрут там, где коммуникация строится вокруг ботов, а не обычных чатов или личных сообщений.

[Главный хаб Deskgram 2](https://github.com/Deskgram-2/deskgram-2-telegram-automation) · [Сайт](https://deskgram2.com/) · [Telegram-бот](https://t.me/DG2welcomebot) · [Web preview](https://deskgram2.com/web-preview?path=%2Fapp-demo%2F&lang=ru)

## Интерактивный Web Preview

[![Interactive Demo](https://img.shields.io/badge/DEMO-Try_in_Browser-brightgreen?style=for-the-badge&logo=google-chrome)](https://deskgram2.com/web-preview?path=%2Fapp-demo%2Ffunctions%2Frequests_bot&lang=ru)

Попробовать модуль в браузере: [Открыть веб-превью](https://deskgram2.com/web-preview?path=%2Fapp-demo%2Ffunctions%2Frequests_bot&lang=ru)

Так можно заранее посмотреть список ботов, действия по постам и лимиты до запуска реальной кампании.

## Скриншоты

![Основной экран](assets/screenshots/bot-requests__main__ru.png)

![Список ботов](assets/screenshots/bot-requests__bot-list__ru.png)

![Действия по постам](assets/screenshots/bot-requests__post-actions__ru.png)

![Лимиты](assets/screenshots/bot-requests__limits__ru.png)

## Кратко о модуле

| Параметр | Что внутри |
|---|---|
| Основная задача | Работа с запросами и действиями через Telegram-ботов |
| Важные блоки | Список ботов, действия по постам, лимиты, аккаунты, логи |
| Полезен для | Bot-first сценариев, execution через ботов, сервисных маршрутов |
| Связанные модули | Создание ботов, Рассылка в ЛС, Сообщения в чаты, Диспетчер задач |

## Что умеет модуль

- работать со списком Telegram-ботов;
- запускать bot-first сценарии действий и запросов;
- управлять лимитами и логикой исполнения;
- использовать отдельный execution-маршрут для бот-интерфейсов;
- дополнять основную коммуникационную сетку вокруг чатов и личных сообщений.

## Быстрый старт

1. Подготовьте список целевых ботов.
2. Настройте нужные действия и рабочие лимиты.
3. Подключите аккаунты и проверьте лог-панель.
4. Запустите сценарий и контролируйте результаты.
5. При необходимости вынесите работу в общую очередь задач.

## Смежные репозитории

- [Главный хаб Deskgram 2](https://github.com/Deskgram-2/deskgram-2-telegram-automation)
- [Создание Telegram-ботов](https://github.com/Deskgram-2/telegram-bot-creator-deskgram)
- [Рассылка в ЛС](https://github.com/Deskgram-2/telegram-direct-messaging-deskgram)
- [Сообщения в чаты](https://github.com/Deskgram-2/telegram-group-messaging-deskgram)
- [Диспетчер задач](https://github.com/Deskgram-2/telegram-task-manager-deskgram)

## FAQ

### Можно ли сначала посмотреть интерфейс до запуска?

Да. В веб-превью уже видны список ботов, действия по постам и блок лимитов.

### Этот модуль нужен только для ботов, которые вы создали сами?

Нет. Это рабочий маршрут для bot-first сценариев в целом, а не только для собственных ботов.
