<a name="page-top"></a>
![redmarketlogo](https://github.com/user-attachments/assets/6c9ebe1d-bd31-4d25-88d0-b3fe52efbe62)

<h1 align="center">Welcome to the RedMarket wiki! </h1>

<p align="center">
  <a href="https://redmarket.click">Visit Site</a>
  &middot;
  <a href="https://github.com/RedR1ghtHand/RedMarket/issues/new?labels=bug&template=bug-report.md">Report Bug</a>
  &middot;
  <a href="https://github.com/RedR1ghtHand/RedMarket//issues/new?labels=enhancement&template=feature-request.md">Request Feature</a>
</p>

&nbsp;<br/>&nbsp;<br/>&nbsp;<br/>&nbsp;

### Start with Docker
Build and run the stack:
```bash
docker-compose up -d --build
```

### Environment setup (.env)
Create an env file from the example and fill/change required values:
```bash
cp .env.example .env
```

Minimal working example:
```env
# Core
DEBUG=True
SECRET_KEY=change-me
ALLOWED_HOSTS=localhost,127.0.0.1
CSRF_TRUSTED_ORIGINS=http://localhost

# Database (choose ONE: SQLite for local OR MySQL for Docker/prod)
# SQLite (default in settings.py)
# (no variables needed)

# MySQL (uncomment only if you enable MySQL in settings)
DB_NAME=redmarket
DB_USER=redmarket
DB_PASSWORD=redmarket
DB_HOST=mysql
DB_PORT=3306

# Redis (for Celery + Channels)
REDIS_HOST=redis
REDIS_PORT=6379
```

> [!NOTE]
> Ensure `localhost` is present in `ALLOWED_HOSTS`.  
> If you switch to MySQL, also switch the Django `DATABASES` block to the MySQL config and ensure the `mysql` service is up in Docker.  
> For Celery/Redis in containers, use `redis://redis:6379/0` for broker/result and `redis` as Channels host.  

Open the app:
```text
http://localhost:8000/
```

***

### Docker Containers Overview
```mermaid
flowchart LR
  subgraph Core_Services
    WEB["web<br/>Django app; HTTP via Daphne/Runserver; live reload; reads .env; :8000"]
  end

  subgraph Data_Stores
    DB["db (MySQL)<br/>creds from .env; persists to mysql_data; :3306"]
    REDIS["redis (Redis 7)<br/>Celery broker/result; Channels layer; persists to redis_data; :6379"]
  end

  subgraph Workers
    CELERY["celery<br/>celery -A redmarket worker -l info; processes async tasks"]
  end

  subgraph Scheduler
    BEAT["celery-beat<br/>celery -A redmarket beat -l info<br/>DatabaseScheduler; periodic jobs"]
  end

  WEB --> CELERY
  CELERY --> BEAT
  WEB --> DB
  WEB --> REDIS
  CELERY --> REDIS
```

### Architecture Snapshot
- Apps: `app_item`, `app_order`, `app_account`, `app_social`.
- Realtime: Channels + channels_redis; `asgi.py` routes HTTP/WebSocket; consumers handle chat and notifications.
- Background Work: Celery worker and beat (django‑celery‑beat) for periodic tasks (e.g., user status updates, notifications).
- Storage: SQLite locally by default; MySQL via Docker in production‑like setups.
- Static: Whitenoise in Django; Bootstrap/Alpine/HTMX via CDN.

### Data Model Highlights
- Items: Category, ItemType, Material, Enchantment with flexible associations.
- Orders: Order + OrderEnchantment; joins item types/materials with pricing and quantities.
- Social: Thread/Message for chat; Reputation for badges; Notification for real‑time toasts.

***
|⬆️ <a href="#page-top">Back to top</a>              |:arrow_right: Next Page: [Minecraft Items](https://github.com/RedR1ghtHand/RedMarket/wiki/Minecraft-Items)
|---------------------------|---------------------------|