# K.A.R.M.A. — file synchronization

A Python/NiceGUI application for configuring and running file synchronization jobs. It brings storage adapters, scheduling, local file watching, and sync history together in one interface.

**Use case:** mirror files from a source directory to another location and see what was copied, updated, or deleted. Synchronization is not a versioned backup: changes and deletions can propagate.

## Local demo

1. Use a disposable machine or an isolated development environment. The current app binds to all network interfaces on TCP port **8081**. Do not expose it to the internet or an untrusted network.
2. Install Python with Tk support for the folder chooser. On Linux/macOS, run:

   ```bash
   git clone https://github.com/alex-lik/K.A.R.M.A..git
   cd K.A.R.M.A.
   python3 -m venv .venv
   source .venv/bin/activate
   python -m pip install -r requirements.txt
   python run.py
   ```

3. Open [http://localhost:8081](http://localhost:8081). Create **two disposable folders** and add a sample file to the source. In the UI, configure a one-way local job, run it manually, and inspect the target folder and the history. No cloud account is needed for this walkthrough.

Start with test files. Active configurations can run on startup, and some modes can delete or overwrite files. Do not use valuable data or production credentials to try the application.

## Architecture

| Piece | Responsibility |
| --- | --- |
| [NiceGUI app](src/ui/app.py) | Job configuration, manual triggering, and sync history |
| [Orchestrator](src/core/orchestrator.py) | Coordinates the scheduler, file watchers, and sync service |
| [Sync service](src/sync/service.py) | Executes configured synchronization jobs |
| [SQLite storage](src/core/database.py) | Stores job configurations and history locally |

The UI offers local paths, FTP, SMB, S3, Google Drive, and Dropbox as destination types. Remote destinations require provider-specific setup. Use the local walkthrough before evaluating any remote adapter; this README does not certify every provider or deployment mode.

## По-русски

K.A.R.M.A. объединяет настройку синхронизации, расписание, наблюдение за локальными файлами и историю запусков. Для первого прогона используй две временные папки и одностороннюю синхронизацию вручную. Интерфейс запускается на порту **8081**. Не выставляй его в интернет и не используй для первого прогона рабочие файлы: изменения и удаления могут переноситься на другую сторону.

[MIT license](LICENSE)
