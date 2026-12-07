# Discord Enrollment Bot

A Python bot for Discord study communities. It verifies student subscriptions by email through Supabase and assigns Discord roles based on course access.

## Main features

- `/verificar` opens a verification ticket. The bot checks subscription status, assigns eligible roles, and supports manual review.
- `/criarquestao` lets students submit questions by subject. The bot tracks resolved questions and favorites, and can archive question materials in Google Drive.
- `/enquete` creates polls with optional XP. Students can check their progress with `/nivel` and see the server leaderboard with `/ranking`.

## Project layout

- [`main.py`](main.py) starts the bot and initializes Supabase and Google Drive.
- [`database_consult.py`](database_consult.py) looks up students, subscriptions, and course access across two Supabase projects.
- [`scripts/`](scripts/) contains the Discord commands, event handlers, and interactive components.
- [`questoes_data/`](questoes_data/) stores local question and favorite data.

## Running the bot

Dependencies are listed in [`requirements.txt`](requirements.txt). Set `DISCORD_TOKEN`, `ROLE_ID_ALUNO`, `SUPABASE_URL`, `SUPABASE_KEY`, `SUPABASE_URL_2`, and `SUPABASE_KEY_2` in `.env`, and place the Google Drive credentials in `service_account.json` at the repository root.

Enable the Server Members and Message Content intents for the bot in Discord. If you use a different server or Drive folder, update the channel, category, role, and folder IDs in the code. Start the bot from the repository root with `python main.py`.
