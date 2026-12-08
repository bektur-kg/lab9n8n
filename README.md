# Лабораторная работа 9. n8n: workflow, надёжность и ИИ-агент

Бектур Токтобеков

- [Отчёт](Lab9_Report_Toktobekov.docx)
- [Google-таблица Helpdesk_Toktobekov](https://docs.google.com/spreadsheets/d/1QYsGKk0S4YSeuSqJ6XHPEiqknowizAUqht0dIngWbzA/edit?usp=sharing)
- Telegram-бот: [@helpdesk_bektur_bot](https://t.me/helpdesk_bektur_bot)

## Workflow

| Файл | Назначение |
|---|---|
| [1_helpdesk_workflow.json](workflows/1_helpdesk_workflow.json) | Обработка заявки (части 1–2) и копия в PostgreSQL |
| [2_error_handler.json](workflows/2_error_handler.json) | Сообщение о сбое в Telegram |
| [3_helpdesk_agent.json](workflows/3_helpdesk_agent.json) | Вариант с ИИ-агентом (часть 3) |
| [4_bonus_daily_digest.json](workflows/4_bonus_daily_digest.json) | Ежедневная сводка (бонус) |
