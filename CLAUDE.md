# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **Xianyu (闲鱼) multi-account management system** with intelligent auto-reply, automated delivery, and order management capabilities. It's designed for managing multiple Xianyu accounts simultaneously with real-time WebSocket communication and AI-powered customer service.

**Important**: This project is for learning and research purposes only. Commercial use is prohibited.

## Core Architecture

### System Design
The system follows an **event-driven async architecture**:

```
Start.py (Entry Point)
    ↓
CookieManager (Multi-account orchestrator)
    ↓
XianyuLive instances (WebSocket clients per account)
    ↓
Message Processing → AIReplyEngine / Keyword Matching
    ↓
Order Status Handler → Auto Delivery
    ↓
SQLite Database (Persistent storage)
```

### Key Components

**Entry Point & Coordination**
- `Start.py` - Main entry point. Initializes CookieManager, starts FastAPI server in background thread, manages async event loop
- `cookie_manager.py` - Manages multiple Xianyu accounts, spawns XianyuLive tasks, handles lifecycle (add/remove/reload cookies)
- `config.py` - Configuration loader using singleton pattern for `global_config.yml`

**Core Business Logic**
- `XianyuAutoAsync.py` - XianyuLive class handles WebSocket connection, message receiving, and protocol message parsing
- `ai_reply_engine.py` - Unified AI reply engine supporting OpenAI/Gemini/Anthropic/DashScope APIs with context-aware responses
- `order_status_handler.py` - Order state machine with validation logic (processing → pending_ship → shipped → completed/cancelled)
- `reply_server.py` - FastAPI application serving web UI and RESTful APIs

**Data Layer**
- `db_manager.py` - SQLite database manager with thread-safe operations, encryption for sensitive fields (cookie values, passwords)
- `cookie_manager.py` - Database-backed cookie/keyword persistence

**Utilities (utils/ directory)**
- `xianyu_slider_stealth.py` - Playwright-based slider captcha solver
- `qr_login.py` - QR code login manager
- `item_search.py` - Item search and fetching
- `notification_dispatcher.py` - Multi-channel notification dispatching
- `image_uploader.py` - Image upload handler
- `refresh_util.py` - Item refresh utilities

## Development Commands

### Local Development
```bash
# Install dependencies
pip install -r requirements.txt

# Install Playwright browser (required for slider captcha)
playwright install chromium
playwright install-deps chromium  # Linux only

# Start development server
python Start.py
# Access at http://localhost:8090
```

### Docker Deployment
```bash
# Using deployment script (recommended)
chmod +x docker-deploy.sh
./docker-deploy.sh

# Or manually with Docker Compose
docker compose up -d --build

# Access web UI
# Default config: http://localhost:9000
# China config: http://localhost:8000
```

### Testing
```bash
# Run specific test file (if exists)
python test.py

# No comprehensive test suite currently exists
# Manual testing through web UI is primary testing method
```

## Important Architecture Patterns

### Async/Await Concurrency Model
- **All I/O operations must be async**: WebSocket, HTTP requests, database queries (when in async context)
- **Event loop management**: Start.py creates event loop, CookieManager spawns XianyuLive tasks as asyncio.Task
- **Docker compatibility**: Uses `_DockerEventLoopPolicy` to fix subprocess issues in containers (see XianyuAutoAsync.py)

### Multi-User Data Isolation
- Each user has isolated data in SQLite (user_id foreign keys throughout schema)
- CookieManager tracks `user_id` per cookie, XianyuLive instances created with user context
- Bearer token authentication for all API endpoints (see `security = HTTPBearer()` in reply_server.py)

### WebSocket Message Flow
```
XianyuLive.main() loop:
  1. Connect WebSocket with cookies
  2. Send auth/init messages
  3. Receive protobuf messages → blackboxprotobuf.decode()
  4. Route to handlers:
     - Chat messages → Process for auto-reply
     - Order updates → OrderStatusHandler
     - System messages → Notification dispatcher
  5. Auto-reconnect on connection loss
```

### Auto-Reply Priority Chain
```
1. Specified product reply (highest priority)
2. Product-specific keywords
3. General keywords
4. Default message
5. AI reply (lowest priority, context-aware)
```

### Database Schema (Key Tables)
- `users` - User accounts with authentication
- `cookies` - Xianyu account credentials (encrypted value field)
- `keywords` - Auto-reply keyword pairs
- `items` - Collected item information
- `delivery_rules` - Auto-delivery rules matching items to content
- `orders` - Order tracking with status history
- `notifications` - Notification channel configurations

### Configuration Management
- `global_config.yml` - Runtime configuration (WebSocket endpoints, intervals, API URLs)
- Environment variables override: `DB_PATH`, `API_PORT`, `SECRET_ENCRYPTION_KEY`
- Config.py singleton pattern: `from config import AUTO_REPLY, WEBSOCKET_URL`

### Error Handling & Recovery
- **WebSocket**: Auto-reconnect with exponential backoff in XianyuLive
- **Database**: Thread.RLock for concurrent access, automatic migration on startup
- **Cookie refresh**: Automatic token refresh via `TOKEN_REFRESH_INTERVAL`
- **Slider captcha**: Playwright browser automation when WebSocket captcha detected

## Code Conventions

### Import Order (as used in this codebase)
1. Standard library imports
2. Third-party imports (asyncio, websockets, fastapi, etc.)
3. Local application imports (from utils, from db_manager, etc.)

### Logging
- Use `loguru.logger` exclusively (not Python's built-in logging)
- Format: `logger.info(f"【{cookie_id}】Message with context")` - cookie_id prefix for per-account tracking
- Error logging must include traceback: `logger.error(f"Error: {e}", exc_info=True)`

### Database Access
- Always use `db_manager` singleton instance: `from db_manager import db_manager`
- Sensitive fields auto-encrypted/decrypted via `_encrypt_secret()` / `_decrypt_secret()`
- Thread-safe operations: DBManager uses `threading.RLock()` internally

### Adding New Features
1. **New API endpoint**: Add to `reply_server.py` with appropriate authentication dependency
2. **New database table**: Add migration to `db_manager.py.init_db()`
3. **New message handler**: Register in XianyuLive message routing switch
4. **New utility module**: Place in `utils/` directory with clear naming

## Common Tasks

### Adding a New Xianyu Account
Via web UI: Account Management → Add Account → Enter Cookie string
Or programmatically: `cookie_manager.add_cookie(cookie_id, cookie_value, user_id)`

### Modifying Auto-Reply Behavior
1. **Keyword-based**: Add entries in database via Web UI or `db_manager.add_keyword()`
2. **AI-based**: Configure AI settings in web UI (supports OpenAI-compatible APIs)
3. **Default message**: Modify `AUTO_REPLY.default_message` in `global_config.yml`

### Debugging WebSocket Issues
- Check logs for `【{cookie_id}】` prefixed messages
- Verify cookie validity via web UI "Refresh" button
- Inspect WebSocket traffic: Set `LOG_CONFIG.level = DEBUG` in `global_config.yml`

### Deploying Updates
1. Update code
2. Increment version in `static/version.txt`
3. Run `python release_precheck.py` to validate
4. Commit and push to main branch
5. GitHub Actions auto-creates release with `update_files.json`
6. Running instances auto-update via `auto_updater.py`

## File Structure Notes

- `static/` - Frontend assets (single HTML file with embedded CSS/JS, production-optimized)
- `data/` - SQLite databases and runtime data (gitignored)
- `logs/` - Application logs with rotation (gitignored)
- `browser_data/` - Playwright browser profiles (gitignored)
- `trajectory_history/` - WebSocket message dumps for debugging (gitignored)
- `utils/` - Shared utility modules, imported by both core and API layers

## Security Considerations

- Cookie values encrypted at rest in database using Fernet symmetric encryption
- Bearer token authentication with 24-hour expiration
- Rate limiting and brute-force protection on login endpoints
- Sensitive fields masked in logs (`mask_sensitive_text()` function)
- Never commit `global_config.yml` with real credentials or cookies

## Platform-Specific Notes

### Windows
- Console encoding fixed in `Start.py._setup_console_encoding()` for UTF-8 output
- Use `vct` for async subprocess compatibility

### Linux/Docker
- Playwright requires `playwright install-deps chromium` for system dependencies
- Use Xvfb for headful browser mode: set `USE_XVFB=true` environment variable
- asyncio child watcher fix applied in `Start.py`

### macOS
- No special considerations beyond standard Python 3.11+ requirement
