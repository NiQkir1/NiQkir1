<div align="center">

# Кирилл Чечулин
### Software Engineer · Backend & AI Systems

[![Telegram](https://img.shields.io/badge/Telegram-@rustyspy-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/rustyspy)
[![Email](https://img.shields.io/badge/Email-jotrykastik@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:jotrykastik@gmail.com)

<p align="center">
  <b>Минск, Беларусь</b> &nbsp;·&nbsp; <b>БГУИР (ФИТиУ) '28</b>
</p>

<p align="center">
  Проектирую бэкенд-системы и распределённые сервисы (<b>Clean Architecture</b>, <b>CQRS</b>, <b>Event-Driven</b>),<br/>
  разрабатываю <b>AI/ML-системы</b>, <b>RAG-пайплайны</b> и высокопроизводительные сервисы на <b>.NET</b>, <b>Python</b>, <b>Go</b> и <b>C++</b>.
</p>

</div>

---

## Ключевые проекты

### AI / ML и FinTech

#### [Дай Лапу — платформа пристройства животных](https://github.com/balobol229-cmd/tbank) &nbsp;·&nbsp; `Т-Банк Хакатон`
> **Результат:** `ROC-AUC = 0.7865` (PetFinder, `14 993` анкеты) · `Exposure Gini`: `0.856 → 0.553` · Покрытие каталога: `21.0% → 73.8%`

Веб-платформа и Telegram Mini App с полноэкранным свайпером (`100dvh`), прозрачным финансовым отчётом сборов и расходов, админкой приюта и авторизацией по ролям. В рекомендациях работает 3-слойный Fair-AI реранкер («Второй шанс») с онлайн-обучением Rocchio/UCB поверх 5-fold ансамбля LightGBM + CatBoost.

`ASP.NET Core (.NET 10)` `SQLite` `LightGBM` `CatBoost` `Python` `Telegram Mini App` `Docker`

---

#### [Avito NLP — Извлечение максимальной цены покупателя](https://github.com/NiQkir1/avito-train) &nbsp;·&nbsp; `Тестовое задание Avito`
> **Результат:** **`0.93880` Macro-F1** на Stepik (при оценочном потолке данных `0.945–0.955`)

Посимвольное извлечение цены из реальных диалогов торга по 4 вертикалям (`Goods`, `Transport`, `Realty`, `Services`). Ансамбль из 3 семейств 4-bit QLoRA LLM (`AvitoTech/avibe 8B`, `Qwen2.5-3B`, `Qwen3-4B`), 4 разнородных QA-энкодеров и 2 бинарных классификаторов с `20×5` OOF-калибровкой порогов.

`Python` `PyTorch` `Transformers` `PEFT / QLoRA` `ruRoberta` `Jupyter`

---

#### [BankHack — Corporate Bank AI Assistant](https://github.com/NiQkir1/banchack)
Корпоративный веб-банк (BYN/USD) с Multi-Step AI-ассистентом (22 B2B-инструмента), доменной моделью `PAYDOCBY`, контуром **Zero-PII-to-LLM** (`AES-256-GCM` + Fail-Closed DLP + `LLM-as-a-Judge` в Langfuse), двухфазным HITL 2.0 подтверждением, 4-ролевым RBAC, живым поиском по дереву ЕРИП (`raschet.by`) и локальным OCR (`tesseract.js`).

`.NET 9` `Angular 19` `PostgreSQL 16` `Langfuse` `Grafana / Loki` `Docker Compose` `NVIDIA NIM`

---

#### [Enterprise RAG Knowledge Base Pipeline](https://github.com/NiQkir1/rag-knowledge-pipeline)
Event-Driven RAG-пайплайн с разделением на асинхронный идемпотентный инжест (`SHA-256`, `UUID v5`, DLQ) и синхронный ретривал: Document-Level ACL, гибридный поиск **BM25 + pgvector** через RRF, Cross-Encoder реранкинг, Circuit Breaker с фолбэком на Ollama и трассировка Langfuse.

`.NET 9` `Python` `FastAPI` `PostgreSQL 16 (pgvector)` `Redpanda` `MinIO S3` `Ollama`

---

#### [T1 SmartSupport](https://github.com/NiQkir1/SmartSupportHakaton) &nbsp;·&nbsp; `4-е место · Финалист хакатона Т1`
> **Результат:** Top-3 точность `92–95%` · Сжатие обращений до `70%` · Ответ за `3–7 с`

AI-система поддержки операторов на базе RAG (`BAAI/bge-m3`) и LLM (`Qwen2.5-72B-Instruct`): автоматическая нормализация сленга и англицизмов (`30+` правил), петля обратной связи операторов (`+15%`) и контейнеризация в Docker.

`Python 3.11` `Flask` `bge-m3` `Qwen2.5-72B` `Docker Compose`

---

### Системная разработка и утилиты

| Проект | Описание | Стек |
|---|---|---|
| **[HTP Minsk Crawler & Dashboard](https://github.com/NiQkir1/htp-minsk-crawler)** | Многопоточный краулер (`30+50` горутин) по `1055+` резидентам ПВТ Минск: сбор HR-почт (вкл. `data-cfemail`), Telegram, детекция стеков и интерактивный веб-дашборд | `Go` `Python` `HTML/JS` |
| **[3D GravitySimulator](https://github.com/NiQkir1/GravitySimulator)** | Интерактивный 3D-симулятор N-body гравитации с упругими/неупругими столкновениями, траекториями, свободной камерой и редактором тел | `C++` `OpenGL 3.3` `GLFW` `Dear ImGui` |
| **[Sea Battle / Морской бой](https://github.com/NiQkir1/sea-battle-cpp)** | Консольная игра на C++17: шаблонное поле `Board<Size>`, RAII (`std::unique_ptr`), тактический AI-бот (поиск + добивание) и сборка через CMake | `C++17` `STL` `CMake` |

---

<div align="center">
  <sub>Открыт к предложениям о сотрудничестве и интересным задачам · <a href="https://t.me/rustyspy">@rustyspy</a></sub>
</div>
