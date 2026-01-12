- Fully Dockerized Django application  
- Reverse-proxied via Nginx  
- Gunicorn WSGI server  
- SQLite database with persistent volume  
- Static files served via Nginx  
- Ready-to-run using Docker Compose  

---

## Quick Start

1. **Clone the repository:**
```bash
git clone <repo-url>
cd Devops-Intern-Task
Ensure .env exists (example .env included):

2.Start the application using Docker Compose:
docker compose up --build

Access the application in your browser:

API endpoints: http://localhost/api/hello/
