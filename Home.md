# Кухни мира

Проект для регионального этапа чемпионата **«Профессионалы» 2027**, компетенция **Веб-технологии**.

**Версия:** 1.3.0  
**Репозиторий:** [Nikolaj-Python/professionals-web-technologies-2027](https://github.com/Nikolaj-Python/professionals-web-technologies-2027)

---

## О проекте

Веб-приложение кулинарных рецептов «Кухни мира»: каталог, избранное, покупка платных рецептов, личный кабинет и админ-панель.

Три конкурсных модуля собраны в одном монорепозитории.

| Модуль | Технологии | Папка |
|--------|------------|--------|
| **A** — вёрстка | HTML5 + CSS3 (без JS) | `module_a/` |
| **B** — сервер и API | Laravel *(основной)* / FastAPI *(альтернатива)* | `module_b/`, `module_b_fastapi/` |
| **V** — SPA | Vue 3, Router, Pinia, WebSocket | `module_v/` |

---

## Быстрый старт

```bash
git clone https://github.com/Nikolaj-Python/professionals-web-technologies-2027.git
cd professionals-web-technologies-2027
docker compose up --build



Админка: http://localhost:8000/admin/recipes/create

FastAPI - http://localhost:8000/)](http://localhost:8000/
API Docs -http://localhost:8000/docs
Админка - http://localhost:8000/admin/login
Laravel - http://localhost:8080/
Vue SPA - http://localhost:5173/

Учётки:
admin@champ2026.lan / champ2026
user@champ2026.lan / Champ2026

