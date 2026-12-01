[English](README.md) · **Русский**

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

![Кнопка Connect ChatGPT в инструкции Wiley](assets/wiley-connect.png)

[Источник: инструкция Wiley](https://prod.webflow.wiley.com/en-kr/research/products/wiley-scholar-gateway/getting-started)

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

![Адрес сервера и вкладка ChatGPT на сайте Machine Library](assets/machine-library.png)

*Вкладка ChatGPT в инструкции Machine Library. Для текущего меню Plugins используйте путь из промпта выше.*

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

![Вкладка Skills и пункт Create with chat в меню Add](assets/chatgpt-skills.png)

*Создание скилла через меню Add → Create with chat.* [Источник: OpenAI](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)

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

### Сколько продукта удалось выделить?

> Найди опыт с 3-(трифторметил)бензальдегидом и морфолином в присутствии гипофосфита. Какой выделенный выход?

**52% (128 мг).** У Fatkulin и соавт. JOC 2025 это соединение **3df**. При восстановительном аминировании 3-(трифторметил)бензальдегида морфолином в присутствии NaH₂PO₂·H₂O авторы получили **89% по ЯМР** и выделили **52%** после хроматографии. Оба числа относятся к одному опыту на странице S9. [Статья](https://doi.org/10.1021/acs.joc.5c00962) · [Supporting Information](https://doi.org/10.1021/acs.joc.5c00962.s001)


![Фрагмент страницы S9 для 3df. Выделены 89% по ЯМР и 128 мг (52%) после хроматографии.](assets/3df-si-s9.png)

*Скриншот страницы S9, Fatkulin и соавт., 2025. Фрагмент обрезан, численные результаты подсвечены.* [Страница исходного PDF](https://doi.org/10.1021/acs.joc.5c00962.s001) · [Лицензия CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)

### Как получить другой региоизомер триазола?

> У меня терминальный алкин и органический азид. Какой катализатор выбрать, если нужен 1,5-дизамещённый 1,2,3-триазол? Найди первичные работы для обоих региоизомеров.

| Целевой продукт | Что показал эксперимент |
| --- | --- |
| **1,4-дизамещённый триазол** | Tornøe, Christensen и Meldal использовали Cu(I) для региоспецифического циклоприсоединения, в том числе при твёрдофазном синтезе пептидов. [J. Org. Chem., 2002](https://doi.org/10.1021/jo011148j) |
| **1,5-дизамещённый триазол** | Zhang и соавт. получили этот региоизомер из терминальных алкинов и органических азидов с **Cp*RuCl(PPh₃)₂**. Это прямой прецедент для запрошенного продукта. [JACS, 2005](https://doi.org/10.1021/ja054114s) |

**Cu(I) · 1,4.** Фрагмент аннотации Tornøe и соавт., обозначение региоизомера подсвечено. [Статья](https://doi.org/10.1021/jo011148j)

![В аннотации указан 1,4-изомер](assets/copper-triazole.png)

**Ru · 1,5.** Фрагмент аннотации Zhang и соавт. в репозитории HKUST. [Запись авторов](https://researchportal.hkust.edu.hk/en/publications/ruthenium-catalyzed-cycloaddition-of-alkynes-and-organic-azides/)

![Комплекс рутения и 1,5-изомер в аннотации](assets/ruthenium-triazole.png)

### Сохранится ли стереохимия при удалении атома азота?

> Можно ли превратить хиральный пирролидин в циклобутан с сохранением стереохимической информации? Покажи выход, dr и ee для одного и того же субстрата.

**цис-47 → цис-48.** На схеме 1 указаны **выход 24%, dr > 20:1 и ee = 97%**. В обсуждении авторы приводят для того же продукта **ee > 97%**. Для соседнего примера **43 → 44** указаны **46% выхода и ee = 97%**. [Hui и соавт., JACS, 2021 · схема 1 и обсуждение](https://pmc.ncbi.nlm.nih.gov/articles/PMC8603356/)

![Фрагмент схемы 1 с превращениями 43 → 44 и цис-47 → цис-48 и данными для каждого продукта](assets/cyclobutane-scheme.jpg)

*Hui и соавт., 2021. Фрагмент схемы 1, изображение обрезано.* [Оригинал](https://doi.org/10.1021/jacs.1c10175) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
