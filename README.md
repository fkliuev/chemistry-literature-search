![Раскрытый научный журнал в колбе на фоне красного диска](assets/cover.jpg)

# Chemistry Literature Search

**Проводил ли кто-нибудь именно эту реакцию?** Скилл ищет экспериментальные прецеденты и показывает, где в статье или Supporting Information проверить субстрат, условия и выход. Ещё он помогает собрать обзор метода или найти обзорные статьи.

## Установка в ChatGPT Desktop

> [!IMPORTANT]
> **До первого поиска обязательно подключите оба коннектора — Wiley Scholar Gateway и Machine Library.** У скилла и каждого источника отдельная установка. Отправьте два промпта ниже по очереди и подтвердите вход в каждый сервис, когда ChatGPT предложит это сделать.

### 1. Подключите Wiley Scholar Gateway

Откройте [Scholar Gateway в каталоге ChatGPT](https://chatgpt.com/plugins/scholar-gateway) или вставьте этот промпт в чат.

```text
Помоги подключить Wiley Scholar Gateway в моём ChatGPT.
Вот приложение Wiley: https://chatgpt.com/plugins/scholar-gateway
Если оно уже подключено, сразу переходи к проверке. Иначе покажи, где нажать
Install или Connect, и дождись, пока я подтвержу вход. Затем выполни поиск
через Scholar Gateway по вопросу «Какие обзоры описывают фотокатализ
в органическом синтезе?». Покажи название одной работы из ответа Wiley.
Если вызов завершился ошибкой, сообщи её.
```

### 2. Подключите Machine Library

Адрес MCP-сервера — `https://mcp.machinelibrary.ai`. Если в Desktop нет кнопки добавления сервера, откройте ChatGPT в браузере под тем же аккаунтом. Доступ к добавлению серверов зависит от тарифа и прав в рабочем пространстве. [Инструкция Machine Library](https://machinelibrary.ai/mcp) · [Настройка MCP в ChatGPT](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)

```text
Помоги подключить Machine Library в моём ChatGPT. Проверь, доступен ли уже
инструмент machinelibrary_search. Если нужно добавить сервер, проведи меня
через Plugins → «+» → Add custom MCP server в веб-версии ChatGPT.
Название: Machine Library. Адрес: https://mcp.machinelibrary.ai
Если нужны права администратора, скажи, какой доступ запросить.
После моего входа выполни machinelibrary_search по теме «organic photoredox
catalysis» и покажи название и ссылку на одну найденную работу.
Если поиск недоступен, сообщи причину.
```

### 3. Установите скилл

Откройте новый чат в приложении ChatGPT и вставьте промпт целиком.

```text
@skill-creator Создай для меня скилл chemistry-literature-search из готового файла:
https://raw.githubusercontent.com/fkliuev/chemistry-literature-search/main/SKILL.md

Используй файл целиком. Сохрани имя, описание и все инструкции, включая поиск
через Wiley Scholar Gateway и Machine Library. Если ссылка не открывается,
попроси меня прикрепить SKILL.md. Когда скилл будет готов, предложи установить его в ChatGPT.
```

Нажмите **Install**, когда ChatGPT предложит установку. Установленный скилл появится в **Plugins → Skills**. Если чат попросит файл, скачайте [SKILL.md](https://raw.githubusercontent.com/fkliuev/chemistry-literature-search/main/SKILL.md) и прикрепите его в том же чате. Доступность Skills зависит от аккаунта и настроек рабочего пространства. [Справка OpenAI](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)

<details>
<summary><strong>Установка в Codex и Claude Code</strong></summary>

Для Codex выполните команду в терминале.

```sh
git clone https://github.com/fkliuev/chemistry-literature-search.git ~/.agents/skills/chemistry-literature-search
```

Для Claude Code замените путь назначения на `~/.claude/skills/chemistry-literature-search`. Если уже есть копия без Git, обновите в ней [SKILL.md](SKILL.md).

</details>

## Примеры запросов

- «Есть ли прецедент однореакторного восстановительного аминирования альдегида гипофосфитом натрия? Укажи, какой реагент взяли и как измеряли выход».
- «Сделай обзор методов фотохимической циклизации нитронов. Для каждой группы методов приведи первичные работы».
- «Найди обзорные статьи по скелетному редактированию гетероциклов за 2022–2025 годы».

## Как проверить результат

Для первого запроса в работе Fatkulin и соавт. можно проверить соединение **3df**. При восстановительном аминировании 3-(трифторметил)бензальдегида морфолином в присутствии NaH₂PO₂·H₂O авторы получили **89% по ЯМР** и выделили **52%** после хроматографии. Оба числа относятся к одному опыту на странице S9. [Статья](https://doi.org/10.1021/acs.joc.5c00962) · [Supporting Information](https://doi.org/10.1021/acs.joc.5c00962.s001)
