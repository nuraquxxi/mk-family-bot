# MK Family: AI-гид в WhatsApp

## Запуск
1. Положите MK_Family_menu_database.csv рядом с bot.py (Python 3.10+, библиотеки не нужны).
2. `python bot.py`, веб-чат: http://localhost:8000
3. Хостинг (Render, Railway и т. п.): команда запуска `python bot.py`.

## Переменные окружения (не коммитить)
- LLM_URL (адрес chat/completions, OpenAI-совместимый), LLM_KEY, LLM_MODEL: необязательно
- OPERATOR_WEBHOOK: куда слать заказ (например, блок в Salebot, Telegram-шлюз)
- Meta Cloud API: WA_TOKEN, PHONE_ID, VERIFY_TOKEN, GRAPH_VERSION (из кабинета Meta)

## Salebot
1. Мессенджеры: подключать только WhatsApp Business API (НЕ по QR-коду: это нарушает правила кейса).
2. В блоке, который ловит любое сообщение, добавьте «API-запрос», тип POST-json.
   - URL: https://ВАШ_АДРЕС/chat
   - JSON-параметры: {"user": "#{client_id}", "text": "#{question}"}
   - Сохраняемые значения: reply->bot_reply
3. Сообщение блока: #{bot_reply}
4. Проверьте сообщение с кавычками и переносом строки: они могут сломать JSON.

## Meta напрямую (если Salebot не принимает тестовый номер)
Webhook: https://ВАШ_АДРЕС/webhook, verify token = VERIFY_TOKEN, подписка messages.
