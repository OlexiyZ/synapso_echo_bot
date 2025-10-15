# Synapso Echo Bot (Stage 1.0)

## Опис
Це базовий прототип Telegram-бота для проєкту **Synapso**, який повертає (echo) будь-яке отримане повідомлення.

## Запуск локально
```bash
pip install -r requirements.txt
python bot.py
```

## Запуск у Docker
```bash
docker build -t synapso-echo-bot .
docker run -d --name synapso-echo synapso-echo-bot
```

## Налаштування
1. Створіть бота через @BotFather.
2. Замініть `YOUR_BOT_TOKEN_HERE` у `bot.py` на свій токен.
3. Надішліть будь-яке повідомлення → отримаєте echo-відповідь.
# synapso_echo_bot
