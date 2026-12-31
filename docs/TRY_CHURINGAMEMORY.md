# Try ChuringaMemory — Early Access 0.1.2

*A short, hands-on handoff: review a project memory in Workspace, then continue it from a new chat through MCP.*

This guide is for the downloadable **Windows x64** release.

## 1. Install from the release ZIP

1. Read the [English](https://github.com/sergey-churinga/ChuringaMemory/blob/main/TERMS.en.md) or [Russian](https://github.com/sergey-churinga/ChuringaMemory/blob/main/TERMS.ru.md) terms before first launch.
2. Download [Early Access 0.1.2](https://github.com/sergey-churinga/ChuringaMemory/releases/tag/v0.1.2-early-access): [`ChuringaMemory-EarlyAccess-0.1.2-20261231-windows-x64.zip`](https://github.com/sergey-churinga/ChuringaMemory/releases/download/v0.1.2-early-access/ChuringaMemory-EarlyAccess-0.1.2-20261231-windows-x64.zip). Its SHA-256 is `a2a98acf7a7e65c986a2d60d2c9b0db787426742a62ed8aabedd00755c5c1670` (also listed in [`SHA256SUMS.txt`](https://github.com/sergey-churinga/ChuringaMemory/releases/download/v0.1.2-early-access/SHA256SUMS.txt)).
3. Extract the **entire ZIP** to a writable folder. The Northstar files are not included in the ZIP; get them from the [public example](https://github.com/sergey-churinga/ChuringaMemory/tree/main/examples/northstar-demo). The ZIP includes `QUICKSTART.en.md` and `QUICKSTART.ru.md`; this guide adds the Northstar handoff to those instructions.
4. To use a project named **Northstar Demo**, register it in a new memory folder **before** starting Workspace. Open PowerShell in the extracted folder and run:

   ```powershell
   $memory = Join-Path (Get-Location) 'memory'
   .\cm.exe init --root $memory --project-id northstar-demo --title "Northstar Demo"
   ```

   This initializes a new memory root with its first project. This is an extra, pre-launch CLI setup verified with the 0.1.2 executable; it is **not** a step in the ZIP Quick Start. The included Quick Start's normal first launch creates **My project** (`my-project`) and supports using that starter or another already-registered project. Do not first run **Open Workspace.cmd** if you want this new root to contain **Northstar Demo**: the renewable owner session cannot create projects after launch. If you have already launched this copy, use its existing registered project; do not overwrite its `memory` folder.

## 2. Open Workspace and confirm its owner tab

1. Run **Open Workspace.cmd** and keep the launcher console open. Alternatively, from PowerShell run `.\Start-Workspace.ps1`; add `-NoBrowser` to print the local URL and open it manually.
2. Open the registered **Northstar Demo** project and its **Suggestions** section. Choose **Pair this tab with the launcher**.
3. Compare all 64 characters of the fingerprint shown in the Workspace tab with the fingerprint in the launcher console. Only if they match exactly, type uppercase `Y` in the console and press Enter; then choose **Approved in the launcher** in the tab. If they differ, leave the request unapproved.
4. Owner access is active in one tab at a time. It can renew while the launcher stays open. After reloading the tab or moving access to another tab, pair again and confirm the new fingerprint; approval replaces the previous tab's access. The session covers only projects registered when the launcher starts. Closing the launcher closes the local service.

## 3. Try the Northstar P2 handoff in Workspace

The [example index](https://github.com/sergey-churinga/ChuringaMemory/blob/main/examples/README.md) describes eight CC0-1.0 synthetic records: a project map, brief, decision, two events, an open task, an unknown, and a recorded mistake. The characters and field-test story are fictional; no real test or production failure is claimed.

Download the eight Markdown files from [`examples/northstar-demo`](https://github.com/sergey-churinga/ChuringaMemory/tree/main/examples/northstar-demo) to a local folder. In Workspace, open **Project setup**, enter the folder path, choose **Browse files**, and select a few UTF-8 text or Markdown files. Start a local Ollama installation with a model installed, choose **Find local Ollama models**, select an available model, and choose **Analyze selected files**. Ollama and its models are separate installs; `qwen2.5:3b` was used in the local acceptance setup.

**First pass:** let Workspace analyze the selected documents, then review the suggestions in the Workspace/P2 queue. Keep the result tied to the fictional field-test event and retain the follow-up described in the source as an open task; do not mark it complete or create a duplicate just for the demo.

When analysis finishes, open **Review suggestions**. Search or sort the proposals, read each proposal and its source, then use **Accept to memory** followed by **Confirm decision** for suggestions you want to keep. Use **Reject** for suggestions you do not want. If Workspace reports a change or conflict, review the versions before deciding. After accepting suggestions, copy the actual record IDs displayed in Workspace for the result and follow-up task.

**This is document analysis, not a confirmed import of ready-made records.** The ZIP Quick Start documents generating and reviewing suggestions; it does not promise that the example files become the same eight accepted records with their original IDs and links. Inspect the results. If an expected record or relationship is missing, do not claim that the published dataset was imported.

## 4. Continue in a fresh MCP chat

For a Codex client that supports local stdio MCP servers, add this entry to its active `config.toml`. Replace both paths with those of the extracted copy. **`CM_ROOT` must point to the same `memory` folder Workspace uses.**

```toml
[mcp_servers.churingamemory_early_access]
command = "C:/ChuringaMemory/cm.exe"
args = ["serve"]
env = { CM_ROOT = "C:/ChuringaMemory/memory" }
```

Start a fresh Codex session with this MCP configuration. Replace the record placeholders below with the **actual IDs shown by Workspace for records you accepted**; do not assume the source-file IDs were preserved.

> Use ChuringaMemory to continue project `<WORKSPACE_PROJECT_ID>`. First retrieve its accepted context. Read the accepted result record `<ACCEPTED_RESULT_ID>` and open follow-up record `<ACCEPTED_TASK_ID>` by these exact IDs. Explain what the fictional field test showed, what the current offline-conflict decision requires, and what remains to be done. Identify the open question and correct any claim that a production failure occurred. Cite the accepted records you used.

**Expected handoff:** the new chat should explain that the fictional story has two offline drafts for the same time slot and a duplicate after synchronization; the current decision is to preserve both candidates and ask a coordinator to resolve the conflict; the retest task is still open; and precedence, notification timing, and audit details remain unresolved. It must not describe this as a real test or production incident.

The standard MCP connection reads memory. Proposal review and acceptance remain in Workspace.

## What this demonstrates — and what it does not

The downloaded app provides Workspace, local memory, and MCP. MCP is the read path for a compatible agent; proposal review and acceptance happen in Workspace. The example shows how an accepted decision, source, event, task, uncertainty, and mistake can help a fresh chat resume work.

This guide does not establish that Workspace imports the example's existing record structure unchanged, that every suggestion will be produced, or that a model will reason correctly. Review sources and package omissions yourself. The dataset makes no claim about real users, deployments, or test results. A complete standard-user run on clean Windows remains a separate check.

## Share your experience

**Developers:** Try this handoff and tell us what the fresh chat recovered, what it missed, and where setup was unclear. Feedback is welcome through [GitHub Issues](https://github.com/sergey-churinga/ChuringaMemory/issues).

---

# Попробуйте ChuringaMemory — Early Access 0.1.2

*Короткий практический сценарий: проверьте память проекта в Workspace, затем продолжите работу из нового чата через MCP.*

Инструкция предназначена для скачиваемого выпуска **Windows x64**.

## 1. Установите приложение из ZIP

1. До первого запуска прочитайте [условия на русском](https://github.com/sergey-churinga/ChuringaMemory/blob/main/TERMS.ru.md) или [английском](https://github.com/sergey-churinga/ChuringaMemory/blob/main/TERMS.en.md).
2. Скачайте [Early Access 0.1.2](https://github.com/sergey-churinga/ChuringaMemory/releases/tag/v0.1.2-early-access): [`ChuringaMemory-EarlyAccess-0.1.2-20261231-windows-x64.zip`](https://github.com/sergey-churinga/ChuringaMemory/releases/download/v0.1.2-early-access/ChuringaMemory-EarlyAccess-0.1.2-20261231-windows-x64.zip). SHA-256: `a2a98acf7a7e65c986a2d60d2c9b0db787426742a62ed8aabedd00755c5c1670` (значение также указано в [`SHA256SUMS.txt`](https://github.com/sergey-churinga/ChuringaMemory/releases/download/v0.1.2-early-access/SHA256SUMS.txt)).
3. Распакуйте **весь ZIP** в папку, куда можно записывать файлы. Набор Northstar в ZIP не входит; его файлы доступны в [публичном примере](https://github.com/sergey-churinga/ChuringaMemory/tree/main/examples/northstar-demo). В ZIP есть `QUICKSTART.ru.md` и `QUICKSTART.en.md`; эта инструкция дополняет их сценарием передачи Northstar.
4. Чтобы использовать проект **Northstar Demo**, зарегистрируйте его в новой папке памяти **до** запуска Workspace. Откройте PowerShell в распакованной папке и выполните:

   ```powershell
   $memory = Join-Path (Get-Location) 'memory'
   .\cm.exe init --root $memory --project-id northstar-demo --title "Northstar Demo"
   ```

   Команда создаёт новую папку памяти с первым проектом. Это дополнительная предварительная настройка через CLI, проверенная с исполняемым файлом 0.1.2; в Quick Start из ZIP такого шага **нет**. Обычный первый запуск по комплектной инструкции создаёт проект **My project** (`my-project`); предлагается использовать его или другой уже зарегистрированный проект. Не запускайте перед этим **Open Workspace.cmd**, если хотите, чтобы новая папка содержала **Northstar Demo**: в продлеваемой сессии владельца нельзя создавать проекты после запуска. Если вы уже запускали эту копию, используйте существующий зарегистрированный проект; не перезаписывайте её папку `memory`.

## 2. Откройте Workspace и подтвердите вкладку владельца

1. Запустите **Open Workspace.cmd** и оставьте окно запуска открытым. Либо откройте PowerShell в распакованной папке и выполните `.\Start-Workspace.ps1`; ключ `-NoBrowser` выведет локальный адрес для ручного открытия.
2. Откройте зарегистрированный проект **Northstar Demo** и раздел **Suggestions / Предложения**. Нажмите **Pair this tab with the launcher / Связать вкладку с запуском**.
3. Сравните все 64 символа отпечатка во вкладке и в окне запуска. Только при полном совпадении введите в окне запуска заглавную латинскую `Y` и нажмите Enter, затем выберите **Approved in the launcher / Подтверждено в окне запуска** во вкладке. Если отпечатки различаются, не подтверждайте запрос.
4. Доступ владельца действует одновременно только в одной вкладке и может продлеваться, пока открыто окно запуска. После перезагрузки вкладки или перехода в другую повторите привязку и подтвердите новый отпечаток; это заменит доступ прежней вкладки. Сессия охватывает только проекты, зарегистрированные на момент запуска. Закрытие окна запуска останавливает локальную службу.

## 3. Проверьте передачу Northstar P2 в Workspace

В [описании примера](https://github.com/sergey-churinga/ChuringaMemory/blob/main/examples/README.md) перечислены восемь синтетических записей CC0-1.0: карта проекта, бриф, решение, два события, открытая задача, неизвестное и зафиксированная ошибка. Персонажи и история полевого испытания вымышлены; реальное испытание или сбой в production не заявляются.

Скачайте восемь файлов Markdown из каталога [`examples/northstar-demo`](https://github.com/sergey-churinga/ChuringaMemory/tree/main/examples/northstar-demo) в локальную папку. В Workspace откройте **Project setup / Настройка проекта**, укажите путь к папке, нажмите **Browse files / Показать файлы** и выберите несколько текстовых файлов или файлов Markdown в UTF-8. Запустите локальный Ollama с установленной моделью, нажмите **Find local Ollama models / Найти локальные модели Ollama**, выберите доступную модель и нажмите **Analyze selected files / Начать анализ выбранных файлов**. Ollama и файлы моделей устанавливаются отдельно; в локальной приёмке использовалась `qwen2.5:3b`.

**Первый проход:** запустите анализ выбранных документов в Workspace, затем проверьте предложения в очереди Workspace/P2. Сохраните связь результата с вымышленным событием полевого испытания и оставьте описанную в источнике следующую задачу открытой; не отмечайте её выполненной и не создавайте дубликат ради демонстрации.

После анализа откройте **Review suggestions / Проверить предложения**. Найдите или отсортируйте предложения, прочитайте каждое и его источник. Нужные предложения сохраните кнопками **Accept to memory / Принять в память**, затем **Confirm decision / Подтвердить решение**. Ненужные отклоните кнопкой **Reject / Отклонить**. Если Workspace сообщает об изменении или конфликте, сравните версии до принятия решения. После принятия предложений скопируйте показанные Workspace фактические ID записей с результатом и последующей задачей.

**Это анализ документов, а не подтверждённый импорт готовых записей.** Quick Start из ZIP описывает создание и проверку предложений; он не обещает, что исходные файлы станут теми же восемью принятыми записями с прежними ID и связями. Проверьте результат. Если ожидаемой записи или связи нет, не утверждайте, что опубликованный набор был импортирован.

## 4. Продолжите в новом чате через MCP

Для клиента Codex с поддержкой локальных MCP-серверов через stdio добавьте эту запись в активный `config.toml`. Замените оба пути на пути своей распакованной копии. **`CM_ROOT` должен указывать на ту же папку `memory`, которой пользуется Workspace.**

```toml
[mcp_servers.churingamemory_early_access]
command = "C:/ChuringaMemory/cm.exe"
args = ["serve"]
env = { CM_ROOT = "C:/ChuringaMemory/memory" }
```

Откройте новый сеанс Codex с этой настройкой MCP. Замените заполнители ниже **фактическими ID записей, которые Workspace показал после принятия**; не предполагайте, что ID исходных файлов сохранились.

> Используй ChuringaMemory для продолжения проекта `<WORKSPACE_PROJECT_ID>`. Сначала восстанови принятый контекст. Прочитай по точным ID принятую запись с результатом `<ACCEPTED_RESULT_ID>` и открытую запись со следующей задачей `<ACCEPTED_TASK_ID>`. Объясни, что показало вымышленное полевое испытание, чего требует текущее решение по офлайн-конфликтам и что ещё нужно сделать. Назови открытый вопрос и исправь любые утверждения о сбое в production. Укажи использованные принятые записи.

**Ожидаемая передача:** новый чат должен объяснить, что в вымышленной истории две офлайн-записи занимают один временной слот и после синхронизации отображаются как дубликат; текущее решение — сохранить обе записи-кандидата и передать конфликт координатору; задача повторного испытания остаётся открытой; приоритет конфликтующих записей, время уведомления и детали аудита не определены. Нельзя описывать это как реальное испытание или инцидент в production.

Штатное подключение MCP читает память. Проверка и принятие предложений остаются в Workspace.

## Что показывает сценарий — и чего не доказывает

В скачиваемом приложении есть Workspace, локальная память и MCP. MCP даёт совместимому агенту доступ на чтение; предложения проверяют и принимают в Workspace. Пример показывает, как принятое решение, источник, событие, задача, неизвестное и ошибка помогают новому чату продолжить работу.

Эта инструкция не подтверждает, что Workspace импортирует исходную структуру примера без изменений, что появятся все предложения или что модель рассуждает без ошибок. Самостоятельно проверяйте источники и пропуски контекста. Набор не содержит утверждений о реальных пользователях, внедрениях или результатах испытаний. Полный запуск обычным пользователем на чистой Windows остаётся отдельной проверкой.

## Поделитесь впечатлениями

**Разработчики:** попробуйте этот сценарий и расскажите, что новый чат восстановил, что пропустил и что было непонятно при настройке. Будем рады отзывам в [GitHub Issues](https://github.com/sergey-churinga/ChuringaMemory/issues).
