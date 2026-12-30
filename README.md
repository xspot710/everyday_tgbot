# Telegram Task Bot

This Python project reads a daily task list from an Excel workbook. In Telegram, use `/today` to view tasks, select an item, record its start and end times, choose a status and add a note. The bot sends the completed record to Firebase Firestore.

The task list opens on request. The current [scheduler module](bot/scheduler.py) has no scheduled reminder implementation. For the separate tracker with SQLite as its primary store, see [telegram-bot](https://github.com/xspot710/telegram-bot).

## Local configuration

The [bot entry point](bot/main.py) uses `python-telegram-bot`. Prepare these files locally before trying the bot. They are excluded by [.gitignore](.gitignore).

| Location | Required content |
| --- | --- |
| `.env` | Set `TELEGRAM_BOT_TOKEN` to your own bot token. |
| `data/serviceAccountKey.json` | Firebase service account credentials for a test project you control. |
| `data/templates/daily_template.xlsx` | A workbook with the columns specified in [core/templates.py](core/templates.py). |

Use these column names exactly and put each task on a separate row.

| 類別 | 任務名稱 | 建議時間 | 預估時長（分鐘） | 備註 |
| --- | --- | --- | --- | --- |
| 範例 | 整理測試資料 | 09:00 | 15 | 示範用 |

Run from the repository root.

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python run.py
```

## Storage and export behavior

**The [SQLite export script](core/backup_firestore.py) deletes each Firestore document after inserting selected fields into `data/records.db`.** It processes the `tasks` collection and does not retain every field. Keep an independent copy of any records you need. The script is separate from the bot startup command.

The [Firestore writer](core/firebase.py) logs write failures. A completion message in Telegram alone does not confirm that Firestore saved the record.

## 🛡 License

This project is licensed under the **MIT License** — see the [LICENSE](./LICENSE) file for details.

---

## ✨ Future Improvements

- Data backup system
- Admin dashboard for reviewing task progress  
- Notification scheduler customization  
- Web-based interface for editing tasks  

---

## 👤 Author

Created by [xspot710](https://github.com/xspot710).
