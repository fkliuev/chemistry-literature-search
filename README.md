![Раскрытый научный журнал в колбе на фоне красного диска](assets/cover.jpg)

# Chemistry Literature Search

**Проводил ли кто-нибудь именно эту реакцию?** Скилл ищет экспериментальные прецеденты и показывает, где в статье или Supporting Information проверить субстрат, условия и выход. Ещё он помогает собрать обзор метода или найти обзорные статьи.

## Установка в ChatGPT Desktop

Откройте новый чат в приложении ChatGPT и вставьте промпт целиком.

```text
@skill-creator Создай для меня скилл chemistry-literature-search из готового файла:
https://raw.githubusercontent.com/fkliuev/chemistry-literature-search/main/SKILL.md

Используй файл целиком. Сохрани имя, описание и все инструкции, включая поиск
через Wiley Scholar Gateway и Machine Library. Если ссылка не открывается,
попроси меня прикрепить SKILL.md. Когда скилл будет готов, предложи установить его в ChatGPT.
```

Нажмите **Install**, когда ChatGPT предложит установку. Установленный скилл появится в **Plugins → Skills**. Если чат попросит файл, скачайте [SKILL.md](https://raw.githubusercontent.com/fkliuev/chemistry-literature-search/main/SKILL.md) и прикрепите его в том же чате. Доступность Skills зависит от аккаунта и настроек рабочего пространства. [Справка OpenAI](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)

> **Источники поиска.** Подключите **[Wiley Scholar Gateway](https://chatgpt.com/plugins/scholar-gateway)** и **[Machine Library](https://machinelibrary.ai/mcp)** в клиенте и включите веб-поиск. Если какой-либо источник недоступен, скилл укажет это в ответе.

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
