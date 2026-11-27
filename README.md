# Domain LLM Assistant

Domain LLM Assistant là một ứng dụng Django dùng nhiều agent AI (LangGraph) để tạo nội dung dài theo lĩnh vực. Người dùng nhập chủ đề, domain, đối tượng đọc, giọng văn, từ khóa và ngôn ngữ; hệ thống tự nghiên cứu, lập dàn ý, cho duyệt dàn ý nếu cần, viết từng phần, biên tập, kiểm chứng, tối ưu SEO, chấm QA và xuất Markdown/HTML/DOCX.

![Sơ đồ tổng quan kiến trúc hệ thống](./docs/images/system_architecture.png)

## Tính Năng Chính

- Multi-agent content pipeline chạy trên **LangGraph**: Coordinator → Research → Outline → ImageResearch → Writer → SectionWriter (fan-out) → JoinDraft → Editor → FactChecker/SEO/QA → Router.
- Hỗ trợ nhiều content type (blog post, technical report, news article, tutorial) và nhiều domain (general, food, tech, marketing, education, finance, healthcare, legal).
- Tùy chọn dừng để người dùng duyệt/sửa outline trước khi viết (`outline_review_required`).
- Tự động tìm ảnh minh họa theo topic và từng section (Wikimedia Commons / Tavily), lọc URL ảnh không đáng tin cậy.
- Quality gate cuối: QA + FactChecker + SEO, có revision loop theo `quality_mode` (`fast` / `standard` / `strict`).
- Dashboard realtime qua WebSocket (Django Channels) để theo dõi tiến trình từng agent.
- Xuất kết quả sang Markdown, HTML hoặc DOCX.
- Định tuyến LLM linh hoạt giữa Ollama (local), Google Gemini và server OpenAI-compatible (ví dụ LM Studio).

## Kiến Trúc Tóm Tắt

```text
Browser Dashboard
  | HTTP + WebSocket
  v
Django + DRF + Channels/Daphne
  | enqueue job
  v
Celery worker
  | runs LangGraph
  v
Coordinator -> Research -> Outline -> ImageResearch -> Writer
  -> SectionWriter* -> JoinDraft -> Editor -> Router
  -> FactChecker / SEO / QA -> Router -> Completed or Revision
```

Chi tiết đầy đủ nằm trong [docs/architecture.md](./docs/architecture.md).

## Tech Stack

| Nhóm | Công nghệ |
| --- | --- |
| Backend | Django 5.1, Django REST Framework 3.15 |
| Realtime | Channels 4.1, channels-redis, Daphne |
| Task queue | Celery 5.4, Redis 7 |
| Database | PostgreSQL 16 (Docker) |
| AI orchestration | LangGraph 0.2, LangChain 0.3, Pydantic 2 |
| LLM providers | Ollama, Google Gemini, OpenAI-compatible server |
| Search / scrape | Tavily, BeautifulSoup4, Playwright |
| Export | markdown2, python-docx |

Chi tiết và lý do lựa chọn nằm trong [docs/tech-stack.md](./docs/tech-stack.md).

## Bắt Đầu Nhanh (Windows)

Yêu cầu: Python 3.11/3.12, Docker Desktop, Ollama, Git, PowerShell.

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements/development.txt
playwright install chromium
docker compose -f docker-compose.dev.yml up -d
copy .env.example .env
python manage.py migrate
python manage.py check_ollama_models
.\start.bat
```

Mở dashboard tại `http://127.0.0.1:8000/`.

`start.bat` không tự khởi động PostgreSQL, Redis hoặc Ollama — hãy chạy Docker services và Ollama trước. Hướng dẫn cài đặt đầy đủ (biến `.env`, chạy thủ công từng service, ghi chú production) nằm trong [docs/deployment.md](./docs/deployment.md).

## Tài Liệu

| Tài liệu | Mục đích |
| --- | --- |
| [docs/deployment.md](./docs/deployment.md) | Cài đặt local trên Windows, cấu hình `.env`, Docker, Ollama, Redis/PostgreSQL, chạy `start.bat`. |
| [docs/architecture.md](./docs/architecture.md) | Sơ đồ tổng quan, cách các thành phần tương tác, mức độ quan trọng P0/P1/P2. |
| [docs/workflow.md](./docs/workflow.md) | Luồng chạy từng bước từ tạo job đến xuất nội dung. |
| [docs/agents/overview.md](./docs/agents/overview.md) | Vai trò từng agent và file code tương ứng. |
| [docs/api.md](./docs/api.md) | REST API và WebSocket events. |
| [docs/database.md](./docs/database.md) | Models chính: Job, AgentRun, Artifact, Revision. |
| [docs/tech-stack.md](./docs/tech-stack.md) | Công nghệ và dependency đang dùng. |
| [docs/pipeline-graph.md](./docs/pipeline-graph.md) | Sơ đồ LangGraph được export từ code. |

## Cấu Trúc Thư Mục

```text
apps/
  agents/       # Các agent LLM (research, outline, writer, editor, qa, ...)
  dashboard/    # Views, WebSocket consumer, routing cho dashboard
  jobs/         # Models Job/AgentRun/Artifact/Revision, API views, Celery tasks
  pipeline/     # LangGraph graph, PipelineState, quality gates
config/         # Django settings (development/production), asgi/wsgi/celery
docs/           # Tài liệu chi tiết hệ thống
templates/      # Template HTML của dashboard
requirements/   # base / development / production dependencies
```

## Chạy Test

```powershell
.venv\Scripts\Activate.ps1
pytest
```

## Bảo Mật

- Không commit `.env`, API key, database password hoặc Django `SECRET_KEY` — `.env` đã nằm trong `.gitignore`.
- Không dùng `SECRET_KEY` có prefix `django-insecure-` cho production.
- Production API/WebSocket yêu cầu session authentication đã đăng nhập.
