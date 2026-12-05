# MyTestXPro Premium Telegram Bot

Telegram test bot: Uzbek, Tajik, Russian and English interface; XML/TXT/DOCX import; admin upload panel; SQLite database; file archive; practice/exam modes; results history; test deletion and statistics.

## 1. BotFather
1. Telegramda `@BotFather` ga kiring.
2. `/newbot` yuboring, nom va username belgilang.
3. Berilgan tokenni nusxalang. Tokenni hech kimga yubormang.

## 2. Admin ID
`@userinfobot` orqali Telegram numeric ID ni oling.

## 3. Local run
```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# Linux/Termux: source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```
`.env` ichida `BOT_TOKEN` va `ADMIN_IDS` qiymatlarini kiriting, so‘ng:
```bash
python main.py
```

## 4. Render + GitHub
1. ZIPni ochib ichidagi `mytestxpro_bot` papkasidagi fayllarni GitHub repository rootiga yuklang.
2. Render → New → Background Worker → GitHub repository.
3. Build command: `pip install -r requirements.txt`
4. Start command: `python main.py`
5. Environment variables: `BOT_TOKEN`, `ADMIN_IDS`.
6. Render worker uchun persistent disk ulang: mount path `/opt/render/project/src/data`, 1 GB. `render.yaml` ham shu sozlamani ko‘rsatadi.

## 5. Test yuklash
Admin akkaunt `/admin` → Test yuklash. Botga `.xml`, `.txt` yoki `.docx` hujjat yuboring.

### TXT formati
Har bir savol alohida bo‘sh qator bilan ajratiladi. To‘g‘ri javob oldiga `+` qo‘yiladi:
```
TEST: Fizika
Zichlik formulasi qaysi?
A) V/m
+B) m/V
C) m*V

Tezlik formulasi qaysi?
A) S*t
+B) S/t
```

## Import compatibility
- MyTestX XML: single choice, multiple choice, true/false, order, collation, word tasks are recognized.
- TXT: simple single-choice question bank.
- DOCX: paragraphs with `A)` options and `+B)` correct option.
- `.mtx`: this sample's binary structure has not been verified, so direct import is disabled. Export the test from MyTestX as XML first.

## Important limitations of this first release
- XML import is mapped to the supplied MyTestX XML structure. Rich formatted text and embedded images are not yet rendered; plain text is imported.
- Order/collation tasks are displayed and accept typed responses, but automatic grading is not enabled until the exact scoring-key representation is confirmed from additional sample files.
- The sample's `TYPE_TASK_WORD` has a `<Word>` field and is imported. Text grading is exact-match.
- SQLite is suitable for a single worker. Keep the Render persistent disk mounted to preserve database and archive after redeploys.

## Security
Never commit `.env` or publish your bot token. If a token is exposed, revoke it with BotFather and create a new one.

## Admin commands
- `/admin` — admin panel
- `/addmod TELEGRAM_ID` — moderator qo‘shish (faqat ADMIN_IDS dagi egasi)
- `/delmod TELEGRAM_ID` — moderatorni olib tashlash
- `/top` — natijalar bo‘yicha TOP-10
- `/cancel` — joriy test holatini bekor qilish
