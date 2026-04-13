# Technology Stack

**Analysis Date:** 2026-04-13

## Languages

**Primary:**
- Java 21 - tradutorDeTela desktop application
- Python 3.8+ - LibreTranslate API server

**Secondary:**
- JavaScript - Embedded in LibreTranslate web UI templates

## Runtime

**Java:**
- JVM 21 (JDK 21)
- Maven for dependency management
- Build tool: `javafx-maven-plugin` 0.0.8

**Python:**
- Python 3.8 - 3.13 (via pyproject.toml)
- WinPython 3.13.12.0 (embedded in tradutorDeTela for portable deployment)
- Package Manager: pip

## Frameworks

**Desktop App (tradutorDeTela):**
- JavaFX 21 - UI framework (javafx-controls, javafx-fxml, javafx-graphics)
- Tesseract OCR 5.3.0 - Optical character recognition for screen text extraction

**Translation API (libretranslate):**
- Flask 2.2.5 - Web framework
- Flask-Limiter 2.6.3 - Rate limiting
- Flask-Babel 3.1.0 - Internationalization
- Flask-Swagger + Swagger-UI - API documentation
- argos-translate-lt 1.12.1 - Machine translation engine
- APScheduler 3.11.2 - Background job scheduling
- Gunicorn (production) / Waitress (development) - WSGI servers
- Redis 4.4.4 - Caching and rate limit storage
- Prometheus Client 0.15.0 - Metrics

## Key Dependencies

**Core (Java):**
- `space.dynomake:libretranslate-java:1.0.9` - Translation API client
- `net.sourceforge.tess4j:tess4j:5.3.0` - OCR engine
- `com.fasterxml.jackson.core:jackson-databind:2.17.0` - JSON processing
- `net.java.dev.jna:jna-platform:5.18.1` - Native access
- `com.github.kwhat:jnativehook:2.2.2` - Global keyboard hooks
- `org.projectlombok:lombok:1.18.44` - Code generation

**Core (Python):**
- `Flask==2.2.5` - Web framework
- `flask-swagger==0.2.14` - API documentation
- `Flask-Limiter==2.6.3` - Rate limiting
- `Flask-Babel==3.1.0` - i18n
- `argos-translate-lt==1.12.1` - Translation engine
- `waitress==2.1.2` - WSGI server
- `redis==4.4.4` - Caching
- `APScheduler==3.11.2` - Job scheduling

## Configuration

**Java App:**
- Entry point: `com.ismaelSS.Main`
- Build config: Maven via `pom.xml`
- Environment: JavaFX properties, user home directory for storage

**Python API:**
- Config via CLI arguments (port, host, threads, char limits, API keys)
- Docker Compose available (`docker-compose.yml`)
- Health check: `/health` endpoint
- Web UI: built-in (can be disabled)

**Port Configuration:**
- LibreTranslate default port: `5000`

## Platform Requirements

**Development:**
- JDK 21 for Java app
- Python 3.8+ for LibreTranslate
- Maven 3.x
- Docker (optional, for containerized deployment)

**Production:**
- Windows desktop for JavaFX app
- Linux/Windows server for LibreTranslate API
- Docker for containerized API deployment
- Minimum 4GB RAM for translation models

---

*Stack analysis: 2026-04-13*