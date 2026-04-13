# External Integrations

**Analysis Date:** 2026-04-13

## APIs & External Services

**Translation Service:**
- LibreTranslate (local) - Self-hosted machine translation API
  - Location: `tradutorDeTela/src/main/java/com/ismaelSS/LibreTranslateManager.java`
  - Implementation: Starts embedded Python server via WinPython
  - Port: 5000 (localhost)
  - Client: `space.dynomake.libretranslate-java` SDK (1.0.9)
  - API endpoints used:
    - `/translate` - Text translation
    - `/languages` - Available language pairs during startup check
    - `/health` - Server health verification
  - No API key required (local instance)

**OCR Engine:**
- Tesseract OCR 5.3.0 - Screen text extraction
  - Dependency: `net.sourceforge.tess4j:tess4j`
  - Language data: English (default), Portuguese support available
  - Runs embedded in Java app

## Data Storage

**Local File System:**
- Preferences: `preferences.json` (JSON file)
  - Location: User working directory
  - Keys: sourceLangCode, targetLangCode, updateIntervalMs
  - Implementation: `tradutorDeTela/src/main/java/com/ismaelSS/storage/PreferencesManager.java`

- Layout Storage: `layout.json`
  - Implementation: `tradutorDeTela/src/main/java/com/ismaelSS/storage/LayoutStorage.java`

- Python Packages: `%USERPROFILE%\.tradutorDeTela\WinPython`
  - Downloaded automatically by LibreTranslateManager

**Database:**
- SQLite (LibreTranslate internal)
  - Path: `./db/api_keys.db` (optional API key storage)
  - Path: `./db/suggestions.db` (translation suggestions)
  - Configuration via `LT_API_KEYS_DB_PATH` env var

## Authentication & Identity

**API Key Auth (LibreTranslate):**
- Optional feature via `LT_API_KEYS=true` environment variable
- Database-backed key storage
- Rate limits per key (configurable)

**Local Auth (Not Used):**
- Desktop app doesn't require authentication
- Translation API runs on localhost only
- No OAuth or external identity providers

## Monitoring & Observability

**Health Checks:**
- `/health` endpoint returns `{"status": "ok"}`
- Used by Java app to verify server readiness
- Implementation: `LibreTranslateManager.isServerReady()`

**Metrics (Optional):**
- Prometheus metrics endpoint: `/metrics`
- Enabled via `LT_METRICS=true`
- Auth token protected: `LT_METRICS_AUTH_TOKEN`

**Logging:**
- Java: Standard output logging via System.out
- Python: Console output

## CI/CD & Deployment

**Java App:**
- Manual build: `mvn javafx:run` or `mvn package`
- Deployment: Independent JAR + bundled WinPython

**Python API:**
- Docker deployment available
  - Image: `libretranslate/libretranslate:latest`
  - Compose: `docker-compose.yml`
- Pip installation: `pip install libretranslate`
- Gunicorn for production WSGI

**Docker Compose:**
- Available in `libretranslate/docker-compose.yml`
- Services: libretranslate (port 5000)
- Health check included

## Environment Configuration

**Required Configuration (Java App):**
- No environment variables needed
- Preferences stored in local JSON file
- LibreTranslate server auto-started on port 5000

**Optional Configuration (LibreTranslate):**
| Variable | Purpose | Default |
|----------|---------|---------|
| `LT_PORT` | Server port | 5000 |
| `LT_HOST` | Bind address | 127.0.0.1 |
| `LT_THREADS` | Worker threads | - |
| `LT_API_KEYS` | Enable API keys | false |
| `LT_LOAD_ONLY` | Preload specific language models | all |
| `LT_UPDATE_MODELS` | Auto-update models on startup | false |
| `LT_CHAR_LIMIT` | Character limit per request | - |
| `LT_REQ_LIMIT` | Requests per minute limit | - |

## Webhooks & Callbacks

**Outgoing:**
- No webhooks configured
- Translation requests made via HTTP REST API

**Incoming:**
- REST API endpoints for external translation clients
- Endpoints: `/translate`, `/detect`, `/languages`, `/frontend/settings`

## Cross-Component Communication

**Java-to-Python:**
- HTTP requests to `http://localhost:5000/translate`
- Java library: `space.dynomake.libretranslate` SDK
- Health polling via `/languages` endpoint

**No Direct Python-to-Java:**
- One-way: Java app calls Python API
- Python API is standalone service

---

*Integration audit: 2026-04-13*