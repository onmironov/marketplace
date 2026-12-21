# ONOV Marketplace

## Скачать для личного ChatGPT

Выберите Editor и **один** вариант Mentor. Если Google Drive недоступен, начните с гостевого Mentor.

При ошибке Developer Name или Long Description скачайте свежий файл из таблицы. Проверьте номер версии перед импортом. Старые ZIP в истории репозитория не обновляются.

| Скачать ZIP | Для чего |
|---|---|
| [Editor 0.1.15](https://raw.githubusercontent.com/onmironov/marketplace/master/onMarketplace/plugins/editor/packaging/chatgpt/Editor-0.1.15.zip) | Правка, перевод и проверка текста без обязательного подключения Drive |
| [Mentor 0.10.5-guest.1 · гостевой](https://raw.githubusercontent.com/onmironov/marketplace/master/onMarketplace/plugins/mentor/packaging/chatgpt/Mentor-0.10.5-guest.1.zip) | Занятия без зависимости от Drive. Итог можно скопировать и продолжить позже |
| [Mentor 0.10.5 · основной](https://raw.githubusercontent.com/onmironov/marketplace/master/onMarketplace/plugins/mentor/packaging/chatgpt/Mentor-0.10.5.zip) | Занятия в чате и сохранение прогресса при подключённом Drive |

1. Скачайте нужные ZIP по ссылкам в таблице. Оставьте их упакованными. Кнопка GitHub **Code → Download ZIP** скачивает весь репозиторий, для импорта нужен отдельный плагин.
2. Откройте [Plugins в браузере](https://chatgpt.com/plugins), выберите **Add ZIP file** и загрузите один архив. Повторите для второго плагина.
3. Выберите плагин в чате. Попробуйте «Хочу за 15 минут разобраться в дробях» для Mentor или «Сократи письмо, сохрани даты и суммы» для Editor.

Если **Add ZIP file** отсутствует, импорт в этом аккаунте не подтверждён. Установка на Free и Go требует проверки. Оба варианта Mentor имеют идентификатор `mentor`. Перед заменой проверьте, какую копию предлагает обновить клиент. [Личные копии не обновляются автоматически](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt).

[Руководство Mentor](onMarketplace/plugins/mentor/README.md) · [Руководство Editor](onMarketplace/plugins/editor/README.md). В ветке `master` и ZIP версия Editor совпадает.

## Как установить каталог без ZIP

**Codex.** Если ONOV Marketplace ещё не подключён, выполните в терминале первую команду один раз. Следующие две устанавливают выбранные плагины независимо друг от друга.

```sh
codex plugin marketplace add https://github.com/onmironov/marketplace.git --ref master
codex plugin add mentor@onov-marketplace
codex plugin add editor@onov-marketplace
```

Для проверки выполните `codex plugin list -m onov-marketplace --json`. Если уже подключён старый тег или локальная папка, [проверьте источник](onMarketplace/plugins/mentor/docs/INSTALLATION.md#смена-источника-в-codex) перед изменениями.

**Личный ChatGPT, включая Go.** Если плагин доступен в [Plugins](https://chatgpt.com/plugins), выберите его и нажмите Install. OpenAI описывает [импорт каталога из GitHub](https://help.openai.com/en/articles/20001504-importing-and-syncing-plugin-marketplaces-from-github) для администраторов рабочих пространств. Установка в Codex не добавляет каталог в обычный чат. Для личного аккаунта есть [импорт копии плагина через ZIP](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt), если эта возможность доступна.

## Как начать работу с Editor

**ChatGPT.** В разделе Plugins выберите Editor, если он доступен в вашем аккаунте. Для импорта администратором используйте адрес репозитория и ветку `master`. Для личного аккаунта есть [инструкция по установке](onMarketplace/plugins/editor/docs/INSTALLATION.md).

Выберите Editor и отправьте текст.

> Сократи для коллег. «Сообщаем, что в случае получения оплаты до 12 мая мы планируем осуществить отправку 18 коробок 14 мая».

[14 режимов правки](onMarketplace/plugins/editor/docs/USER_GUIDE.md) · [Проверка выпуска](onMarketplace/plugins/editor/tests/distribution.md)

## Как начать занятие с Mentor

**Без Google Drive.** В Mentor 0.10.5 подключение необязательно. Укажите тему и время. На паузе скопируйте итог, чтобы продолжить позже. [Скачать ZIP 0.10.5](https://raw.githubusercontent.com/onmironov/marketplace/master/onMarketplace/plugins/mentor/packaging/chatgpt/Mentor-0.10.5.zip) · [Вариант совсем без зависимости Drive](onMarketplace/plugins/mentor/docs/INSTALLATION.md#гостевая-сборка-без-google-drive). Импорт на Go пока не подтверждён.

### 1. Установите Mentor в выбранном клиенте

**ChatGPT.** Откройте **Plugins → Mentor** и нажмите **+**. Если Mentor уже есть в **Installed**, переходите к шагу 2. В личном аккаунте нужна доступная вам копия плагина. Публикация репозитория на GitHub сама по себе не добавляет Mentor в обычный чат.

<details>
<summary>Для администратора ChatGPT · импорт из GitHub</summary>

1. Откройте **Admin → Plugins → Add → Import marketplace**.
2. В **Source** укажите `https://github.com/onmironov/marketplace`. Оставьте **Path** пустым, в **Branch, tag, or commit** введите `master`.
3. Нажмите **Import marketplace** и авторизуйте GitHub с правом чтения репозитория. Проверьте доступ команды к Mentor и Google Drive.

[Инструкция OpenAI по импорту из GitHub](https://learn.chatgpt.com/docs/enterprise/plugin-management).

</details>

**Codex.** Используйте команды в начале страницы. Нужны Codex CLI и Git. [Справка по каталогам Codex](https://developers.openai.com/plugins/build/plugins).

### 2. По желанию подключите Google Drive

В том же аккаунте ChatGPT откройте **Settings → Plugins → Google Drive → Connect**. Выберите свой аккаунт Google и подтвердите запрошенный доступ. Если Drive уже подключён, проверьте выбранный аккаунт. [Справка по подключению](https://help.openai.com/en/articles/11487775-connected-apps-in-chatgpt).

### 3. Начните первое занятие

Выберите Mentor в чате и отправьте сообщение.

> У меня 15 минут. Хочу разобраться в дробях. Начни с одного простого вопроса.

Для сохранения попросите «Сохрани мой прогресс на Google Drive». Выберите или создайте профиль и подтвердите создание папок, если Mentor об этом попросит. Чтобы исключить любые обращения к Drive, скажите «Я гость, без Drive».

[Установка и обновление](onMarketplace/plugins/mentor/docs/INSTALLATION.md) · [Руководство](onMarketplace/plugins/mentor/docs/USER_GUIDE.md) · [Готовность к v1.0](onMarketplace/plugins/mentor/tests/release-readiness.md) · [Изменения](CHANGELOG.md)

## Статус распространения

Ветка `master` содержит Mentor 0.10.5 и Editor 0.1.15. В теге `editor-v0.1.0` остаётся Mentor 0.10.3. Тег `mentor-v0.10.3` сохраняет прежний каталог только с Mentor.

Локальный каталог Codex описан в [marketplace.json](.agents/plugins/marketplace.json). Публичное зеркало [onmironov/marketplace](https://github.com/onmironov/marketplace) получает обновления из GitLab.

[MIT](LICENSE) распространяется на собственные материалы проекта. Права на учебники, пользовательские файлы и сторонние сервисы остаются у их правообладателей.
