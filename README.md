# ONOV Marketplace

**[Editor 0.1.0](onMarketplace/plugins/editor/README.md) · MVP.** Редактор для ChatGPT и Codex помогает написать, сократить, перевести и проверить текст. Для работы в чате Google Drive не нужен.

**[Mentor 0.10.3](onMarketplace/plugins/mentor/README.md) · MVP.** Персональный наставник для ChatGPT и Codex помогает выбрать следующий шаг, проверить знания и вернуться к занятию после перерыва.

## Как начать работу с Editor

**Codex.** В терминале добавьте каталог из [GitHub](https://github.com/onmironov/marketplace) и установите Editor. В этой версии каталога есть оба плагина.

Если у вас уже установлен Mentor из GitHub, сначала [проверьте источник и переключите старый тег](onMarketplace/plugins/editor/docs/INSTALLATION.md#обновление-с-тега-mentor). Если оба плагина уже есть в каталоге, выполните только вторую команду.

```sh
codex plugin marketplace add https://github.com/onmironov/marketplace.git --ref editor-v0.1.0
codex plugin add editor@onov-marketplace
```

**ChatGPT.** В разделе Plugins выберите Editor, если он доступен в вашем аккаунте. Для импорта администратором используйте адрес репозитория и тег `editor-v0.1.0`. Для личного аккаунта есть [инструкция по установке](onMarketplace/plugins/editor/docs/INSTALLATION.md).

Выберите Editor и отправьте текст.

> Сократи для коллег. «Сообщаем, что в случае получения оплаты до 12 мая мы планируем осуществить отправку 18 коробок 14 мая».

[14 режимов правки](onMarketplace/plugins/editor/docs/USER_GUIDE.md) · [Проверка выпуска](onMarketplace/plugins/editor/tests/distribution.md)

## Как начать занятие с Mentor

**Без Google Drive.** [Скачайте гостевой ZIP Mentor 0.10.3-guest.2](https://raw.githubusercontent.com/onmironov/marketplace/master/onMarketplace/plugins/mentor/packaging/chatgpt/Mentor-0.10.3-guest.2.zip). В браузере откройте **Plugins → Add ZIP file**, если этот пункт доступен, и выберите архив без распаковки. [Установка и ограничения](onMarketplace/plugins/mentor/docs/INSTALLATION.md#гостевая-сборка-без-google-drive). Импорт на Go пока не подтверждён.

### 1. Установите Mentor в выбранном клиенте

**ChatGPT.** Откройте **Plugins → Mentor** и нажмите **+**. Если Mentor уже есть в **Installed**, переходите к шагу 2. В личном аккаунте нужна доступная вам копия плагина. Публикация репозитория на GitHub сама по себе не добавляет Mentor в обычный чат.

<details>
<summary>Для администратора ChatGPT · импорт из GitHub</summary>

1. Откройте **Admin → Plugins → Add → Import marketplace**.
2. В **Source** укажите `https://github.com/onmironov/marketplace`. Оставьте **Path** пустым, в **Branch, tag, or commit** введите `mentor-v0.10.3`.
3. Нажмите **Import marketplace** и авторизуйте GitHub с правом чтения репозитория. Проверьте доступ команды к Mentor и Google Drive.

[Инструкция OpenAI по импорту из GitHub](https://learn.chatgpt.com/docs/enterprise/plugin-management).

</details>

**Codex на компьютере.** Для установки с [GitHub](https://github.com/onmironov/marketplace) нужны Codex CLI и Git. Аккаунт GitHub и ключ SSH не требуются. Выполните в терминале две команды по очереди.

```sh
codex plugin marketplace add https://github.com/onmironov/marketplace.git --ref mentor-v0.10.3
codex plugin add mentor@onov-marketplace
```

Начните новый сеанс Codex, чтобы он загрузил плагин. [Справка по каталогам Codex](https://developers.openai.com/plugins/build/plugins).

### 2. Подключите Google Drive

В том же аккаунте ChatGPT откройте **Settings → Plugins → Google Drive → Connect**. Выберите свой аккаунт Google и подтвердите запрошенный доступ. Если Drive уже подключён, проверьте выбранный аккаунт. [Справка по подключению](https://help.openai.com/en/articles/11487775-connected-apps-in-chatgpt).

### 3. Начните первое занятие

Выберите Mentor в чате и отправьте сообщение.

> У меня 15 минут. Хочу разобраться в дробях. Начни с одного простого вопроса и сохрани мой прогресс на Google Drive.

При первом сохранении выберите или создайте профиль и подтвердите создание папок, если Mentor об этом попросит. Для занятия без сохранения пропустите шаг 2 и замените последнюю фразу на «Я гость, начнём без Drive».

[Установка и обновление](onMarketplace/plugins/mentor/docs/INSTALLATION.md) · [Руководство](onMarketplace/plugins/mentor/docs/USER_GUIDE.md) · [Готовность к v1.0](onMarketplace/plugins/mentor/tests/release-readiness.md) · [Изменения](CHANGELOG.md)

## Статус распространения

Тег `editor-v0.1.0` содержит Editor и Mentor. Тег `mentor-v0.10.3` сохраняет прежний каталог только с Mentor. Если каталог с обоими плагинами уже подключён, для добавления Mentor достаточно второй команды из его инструкции.

Локальный каталог Codex описан в [marketplace.json](.agents/plugins/marketplace.json). Публичное зеркало [onmironov/marketplace](https://github.com/onmironov/marketplace) получает обновления из GitLab.

[MIT](LICENSE) распространяется на собственные материалы проекта. Права на учебники, пользовательские файлы и сторонние сервисы остаются у их правообладателей.
