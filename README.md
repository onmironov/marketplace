# ONOV Marketplace

**[Mentor 0.10.2](onMarketplace/plugins/mentor/README.md) · приватный MVP.** Персональный наставник для ChatGPT и Codex помогает выбрать следующий шаг, проверить знания и вернуться к занятию после перерыва.

## Как начать занятие с Mentor

### 1. Установите Mentor в выбранном клиенте

**ChatGPT.** Откройте **Plugins → Mentor** и нажмите **+**. Если Mentor уже есть в **Installed**, переходите к шагу 2. В личном аккаунте нужна доступная вам копия плагина. Доступ к приватному GitHub сам по себе не добавляет Mentor в обычный чат.

<details>
<summary>Для администратора ChatGPT · импорт из GitHub</summary>

1. Откройте **Admin → Plugins → Add → Import marketplace**.
2. В **Source** укажите `https://github.com/onmironov/marketplace`. Оставьте **Path** пустым, в **Branch, tag, or commit** введите `mentor-v0.10.2`.
3. Нажмите **Import marketplace** и авторизуйте GitHub с правом чтения репозитория. Проверьте доступ команды к Mentor и Google Drive.

[Инструкция OpenAI по импорту из GitHub](https://learn.chatgpt.com/docs/enterprise/plugin-management).

</details>

**Codex на компьютере.** Для установки из [приватного GitHub](https://github.com/onmironov/marketplace) нужны Codex CLI и доступ к репозиторию по SSH. Выполните в терминале две команды по очереди.

```sh
codex plugin marketplace add git@github.com:onmironov/marketplace.git --ref mentor-v0.10.2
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

Тег MVP — `mentor-v0.10.2`. [Объём выпуска и ограничения](onMarketplace/plugins/mentor/CHANGELOG.md). Предыдущий тег `mentor-v0.10.0` сохранён.

Локальный каталог Codex описан в [marketplace.json](.agents/plugins/marketplace.json). Для закрытой проверки создан приватный репозиторий GitHub `onmironov/marketplace`. Публичный доступ требует отдельного решения владельца. Исходная версия ведётся в GitLab.

[MIT](LICENSE) распространяется на собственные материалы проекта. Права на учебники, пользовательские файлы и сторонние сервисы остаются у их правообладателей.
