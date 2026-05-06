# N8N Local Setup

## Start / Stop
```bash
docker compose up -d    # start
docker compose down     # stop
```

## Access
http://localhost:5678

## Project Structure
~/n8n/
├── docker-compose.yml      # Docker setup
├── .env                    # Credentials (not committed)
├── .gitignore              # Ignores .env and .n8n/
├── workflows/              # Exported workflow JSONs
└── README.md               # This file

## Optional
- Add `export-workflows.sh` script to auto backup workflows to GitHub

## Notes
- Workflows are stored in Docker volume `n8n_data`
- Timezone: Asia/Jerusalem
