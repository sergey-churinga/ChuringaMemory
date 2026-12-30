# Case Study: Handing Off Unfinished Bridge Work

**27 December 2026 · 27 декабря 2026**

## English

**Codex paused. The project didn’t.**

As the Codex limit approached, we continued the same task in DeepSeek Harness. ChuringaMemory helped pass the accepted decisions, open constraints, and continuation point to the new agent.

### The Bridge checkpoint

According to the owner's message at 12:35 on 27 December, Codex was stopped with 10% of its limit remaining; Bridge and QA work were interrupted. This cutoff time and remaining quota come from the owner's message, not Codex session logs. The available records do not capture the exact implementation state of Bridge at 12:35.

![Cropped original screenshot of the owner's Codex pause message.](case-study/codex-pause.png)

*EN: Cropped original screenshot of the owner's message pausing Codex; Bridge and QA were interrupted. RU: Обрезанный оригинал скриншота сообщения владельца об остановке Codex; работы по Bridge и QA прерваны.*

A previous-day offline Bridge Worker checkpoint had verified worker restore, but it had not verified the DSH-specific ACP route or the live gate.

The later Bridge report documents a Windows-host ACP route through a loopback relay and durable gateway. Its offline run exercised the ordinary and Bridge paths, including checkpoint restore: five requests reached a local Messages simulator, restore was verified, and no live model call was made.

This was not the end of the Bridge work. The report kept the live gate on hold: DSH-in-Docker isolation, the Linux runtime, relay routing from inside the container, and a negative check against direct provider access were still open. A live A/B pilot still required a separate owner decision.

### What MCP restored

The owner's 13:25 message records Harness reporting that it had recovered the project context through ChuringaMemory. The initial context package was truncated; required records were fetched separately and the current Bridge decision record was read. This restored the task status and next steps, not a complete transcript. The recorded decisions remained unchanged: no live pilot, `live_capable=false`, and no changes to approvals or the planned pilot.

![Cropped original screenshot of Harness reporting MCP context recovery.](case-study/harness-context-restore.png)

*EN: Cropped original screenshot of Harness reporting context recovery and the offline PASS. RU: Обрезанный оригинал скриншота сообщения Harness о восстановлении контекста и офлайн-PASS.*

### Harness continuation—and a timing limit

All times below are Volgograd time (UTC+3). The Harness activity snapshot covers 12:45–13:08:59 and attributes 84 registered calls (83 with usage) to the Bridge task; the five simulator requests are timestamped around 13:08. Together with the owner's messages at 12:35 and 13:25, this supports a sequence of interrupted Codex work, Harness activity, then Harness's report of MCP recovery and offline PASS. The 12:35 cutoff is owner-reported, not confirmed by Codex logs; the diary may have been updated later and is not the source for that time. The exact MCP retrieval time and the implementation state Codex left behind are not logged. The Bridge offline run's zero live model calls refers only to the simulator test; Harness itself made model calls while doing the work. The concrete Bridge continuation confirmed for Harness was five simulated requests and a verified restore.

![Cropped original screenshot of the Bridge offline test results.](case-study/bridge-offline-result.png)

*EN: Cropped original screenshot of the laboratory Bridge run results; the zero live calls apply to this simulator test. RU: Обрезанный оригинал скриншота результатов лабораторного прогона Bridge; ноль живых вызовов относится к этому тесту на имитаторе.*

Later that day, Harness did prepare and locally verify the 0.1.1 candidate; that is separate follow-on work, not a Bridge release.

There is no demonstrated cost saving: usage coverage is incomplete, actual billing is unknown, and no controlled same-task Codex/Harness comparison was made.

## Русский

**Codex остановился. Проект — нет.**

Когда лимит Codex подошёл к концу, мы продолжили ту же задачу в DeepSeek Harness. ChuringaMemory помогла передать новому агенту принятые решения, открытые ограничения и точку продолжения.

### Контрольная точка Bridge

Согласно сообщению владельца в 12:35 27 декабря, Codex остановили, когда оставалось 10% лимита; работы по Bridge и QA прервались. Время остановки и остаток квоты подтверждаются сообщением владельца, а не журналами Codex. Доступные записи не фиксируют точное состояние реализации Bridge в 12:35.

В предыдущей офлайн-контрольной точке Bridge Worker восстановление worker уже подтвердили, но маршрут ACP для DSH и живой допуск не проверяли.

В последующем отчёте Bridge описан ACP-маршрут на Windows-хосте через loopback relay и durable-шлюз. Офлайн-прогон охватил обычную и Bridge-ветви, включая восстановление checkpoint: пять запросов дошли до локального имитатора Messages, восстановление подтвердилось, живых вызовов модели не было.

Это не означало завершения Bridge. В отчёте живой допуск оставался на удержании: изоляция DSH в Docker, Linux-рантайм, маршрут relay из контейнера и отрицательная проверка прямого доступа к провайдеру оставались открытыми. Для живого A/B-пилота требовалось отдельное решение владельца.

### Что восстановил MCP

В сообщении владельца в 13:25 зафиксировано, что Harness отчитался о восстановлении контекста проекта через ChuringaMemory. Первый пакет контекста был усечён; обязательные записи получили отдельно и прочитали актуальную запись с решением по Bridge. Так восстановили статус задачи и следующие шаги, но не полный стенографический журнал. Зафиксированные решения не изменились: живой пилот не запускать, `live_capable=false`, одобрения и план пилота не менять.

### Продолжение в Harness — и предел точности хронологии

Все времена указаны по Волгограду (UTC+3). Снимок активности Harness охватывает 12:45–13:08:59 и относит к задаче Bridge 84 зарегистрированных вызова (у 83 есть usage); пять запросов к имитатору датированы примерно 13:08. Вместе с сообщениями владельца в 12:35 и 13:25 это подтверждает последовательность: Codex прервал работу, Harness продолжил, затем сообщил о восстановлении контекста через MCP и офлайн-PASS. Время остановки 12:35 подтверждено сообщением владельца, а не журналами Codex; запись дневника могла быть добавлена позднее и не служит источником этого времени. Точное время чтения через MCP и состояние реализации, оставленное Codex, в журналах не зафиксированы. Ноль живых вызовов относится только к офлайн-испытанию Bridge на имитаторе; во время работы Harness выполнял вызовы модели. Конкретное подтверждённое продолжение Bridge в Harness — пять синтетических запросов и проверенное восстановление.

Позже в тот же день Harness подготовил и локально проверил кандидата 0.1.1; это отдельная последующая работа, а не выпуск Bridge.

Экономия не доказана: покрытие журналов неполное, фактические начисления неизвестны, а контролируемого сравнения Codex и Harness на одной задаче не было.
