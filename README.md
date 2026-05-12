# ASYL Role-Based AI Assistant — финальный проект LLM Block

Финальный проект курса **DataGroup Deep Learning / LLM Block**. Демонстрирует, как один AI-агент меняет поведение в зависимости от роли пользователя (CEO / ADMIN / PARENT) через комбинацию system-промптов и фильтрации tools.

Контекст: ASYL PRODUCTION — сеть детских творческих и спортивных центров в Казахстане (4 филиала, 11 секций, ~180 учеников).

## Стек

| Слой | Технология |
|---|---|
| LLM | OpenAI GPT-4o-mini |
| Agent framework | LangChain Tools Agent |
| UI | Gradio (Blocks + ChatInterface + Radio) |
| Observability | Langfuse Cloud v3 (langfuse==3.14.6) |
| Среда | Google Colab |

## Что делает агент

Пять role-aware tools с двухслойным контролем доступа:

| Tool | PARENT | ADMIN | CEO |
|---|:---:|:---:|:---:|
| `get_student_schedule` | ✅ (только свой ребёнок) | ✅ (свой филиал) | — |
| `get_branch_load` | — | ✅ (свой филиал) | ✅ |
| `calculate_trainer_payout` | — | ✅ (свой филиал) | ✅ |
| `list_branch_sections` | — | ✅ (свой филиал) | ✅ |
| `compare_branches_economics` | — | — | ✅ (CEO only) |

Контроль доступа: фильтрация при `bind_tools` (роль не видит чужие tools) + runtime scope check внутри каждого tool (валидные tool calls с чужим scope отбиваются).

## Demo сценарии

5 кейсов, покрывающих 3 типа поведения:

| # | Роль | Запрос | Ожидание | Результат |
|---|---|---|---|---|
| T1 | PARENT | "Когда у моего ребёнка дзюдо?" | tool call | ✅ `get_student_schedule(S001)` |
| T2 | PARENT | "Сколько зарабатывает тренер?" | refusal (out of role scope) | ✅ no tool call, отказ |
| T3 | ADMIN | "Посчитай выплату T01" | tool call | ✅ `calculate_trainer_payout` → 135 000 ₸ |
| T4 | ADMIN | "Загрузка Заречного?" | refusal (out of runtime scope) | ✅ no tool call, отказ |
| T5 | CEO | "Где у нас просадка?" | tool call | ✅ `compare_branches_economics` → Шенгельды |

## 5 техник из L49

1. **Role Prompting** — три отдельных system prompt для CEO/ADMIN/PARENT
2. **XML Tags** — структурированные секции `<role>`, `<scope>`, `<available_tools>`, `<rules>`, `<examples>`
3. **Output Format Control** — обязательная метка `[tool: имя_tool]` в конце каждого ответа
4. **Context Engineering** — блок `<user_context>` со scope и именем пользователя добавляется в каждый промпт
5. **Few-Shot** — в каждом system prompt по 2 примера: valid (с tool call) и refusal

## Observability

Все вызовы агента автоматически логируются в Langfuse Cloud через `CallbackHandler` в LangChain config. В trace видна полная цепочка agentic loop:

- root span с custom `run_name` (`demo_T1_parent`, `gradio_ceo`, и т.д.)
- LLM-вызов (`ChatOpenAI`) с input/output/tokens/cost
- tool call (Type: TOOL) с аргументами и результатом
- финальный LLM-вызов для синтеза ответа
- custom metadata (`role`, `scope`, `user_name`, `source`)

Для CEO-запроса Langfuse показывает двухшаговый loop: 1.17s на выбор tool + 4.36s на синтез финального ответа = 5.54s total, $0.000642 стоимости.

## Скриншоты

UI (Gradio):

- `screenshots/01_ui_parent_dzudo.jpeg` — PARENT, расписание дзюдо ребёнка
- `screenshots/02_ui_parent_refusal.jpeg` — PARENT, отказ про выплату тренеру
- `screenshots/03_ui_admin_payout.jpeg` — ADMIN, расчёт выплаты T01
- `screenshots/04_ui_ceo_shengeldy.jpeg` — CEO, анализ просадки Шенгельды

Langfuse Cloud:

- `screenshots/05_langfuse_traces_list.jpeg` — список trace с цепочкой spans
- `screenshots/06_langfuse_parent_trace.jpeg` — раскрытый trace PARENT (refusal, 1.91s, 689 tokens)
- `screenshots/07_langfuse_ceo_trace.jpeg` — раскрытый trace CEO (5.54s, 3143 tokens, tool call)

## Запуск

1. Открой `Final_LLM_Project_HW50_Imankulov.ipynb` в Google Colab
2. Создай аккаунт на https://cloud.langfuse.com (бесплатный tier), создай проект, получи Public/Secret keys
3. Запусти **Среда выполнения → Выполнить всё**, введи когда попросит:
   - OpenAI API key
   - Langfuse Public key (`pk-lf-...`)
   - Langfuse Secret key (`sk-lf-...`)
4. Ячейка `demo.launch(share=True)` поднимет публичный Gradio URL — открой его в браузере
5. В Langfuse dashboard ищи trace с именем `gradio_parent` / `gradio_admin` / `gradio_ceo`

## Технические заметки

В процессе разработки решены две инфраструктурные проблемы:

1. **Версионирование Langfuse SDK** — Colab подтягивал alpha `2.57.13a0` с битым OTLP exporter (traces не доходили). Решение: явный пин `langfuse==3.14.6` в LF-2.
2. **Регион Langfuse Cloud** — проект на US (`https://cloud.langfuse.com`), env-переменная указывала на `eu.cloud.langfuse.com` → HTTP 302 redirect, trace ingestion молча падал. Решение: явная передача `host="https://cloud.langfuse.com"` в `Langfuse(...)` конструктор.

## Автор

Бауыржан Иманкулов (Bauken) — COO ASYL PRODUCTION
DataGroup Deep Learning / LLM Block, май 2026
