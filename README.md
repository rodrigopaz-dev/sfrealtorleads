# SF Realtor Leads

![Status](https://www.istockphoto.com/photos/green-check-mark)
![PHP](https://shields.io)
![Database](https://shields.io)
![Hosting](https://shields.io)

> **Executive Summary:** A full-stack real estate lead management and automation platform. It centralizes lead capture from third-party websites, manages customer lifecycles via a CRM dashboard, and executes automated, cron-based email follow-up workflows.

---

## 🌐 Live Environments & Demo Access

| Component | URL | Purpose |
| :--- | :--- | :--- |
| **Landing / Marketing Site** | ![SF Realtor Leads](https://sfleads.rodrigopazz.com) | Public-facing product showcase and onboarding portal for realtors. |
| **Core CRM Application** | ![SF Realtor Leads App](https://app.sfleads.rodrigopazz.com) | Backend API and authenticated CRM dashboard for managing leads. |

> **Demo Credentials:** To explore the MVP dashboard without registering, use:
> * **Username:** `user`
> * **Password:** `password`

---

## 🏗️ System Architecture

The system follows a decoupled, multi-tier architecture separating presentation, business logic, background workers, and persistent storage across managed cloud providers.

```mermaid
graph TD
    subgraph External ["External Channels"]
        Web[Third-Party Real Estate Websites]
        User((Realtor / Agent))
    end

    subgraph Frontend ["Presentation Layer (GitHub Pages)"]
        UI[Static Web Interface]
    end

    subgraph Backend ["Application Layer (Render - Docker)"]
        API[PHP REST API & Auth]
        Worker[Cron Background Worker]
    end

    subgraph Data ["Data & Messaging Layer"]
        DB[(Aiven Managed MySQL)]
        SMTP[Email Delivery Service]
    end

    User -->|HTTPS| UI
    UI -->|REST / JSON| API
    Web -->|Webhook / POST Lead| API
    API <-->|Read / Write| DB
    Worker -->|Polls Scheduled Tasks| DB
    Worker -->|Triggers Follow-ups| SMTP
```

### Technology Stack & Rationale
* **Frontend (HTML/CSS/JS on GitHub Pages):** Zero-cost, globally distributed CDN hosting for static assets, eliminating application server overhead for UI delivery.
* **Backend (PHP containerized with Docker on Render):** Ensures parity between local and production environments while encapsulating runtime dependencies.
* **Database (MySQL on Aiven):** Provides ACID compliance for lead lifecycle states while offloading backups, patching, and high availability to a managed provider.

---

## 🧠 Architecture Decision Records (ADRs)

### ADR-001: Separate Frontend, Backend, and Database Hosting
* **Status:** Accepted / Implemented (Requires production reliability validation)
* **Context:** The application requires a web interface, server-side PHP processing, and persistent relational storage while keeping initial infrastructure complexity manageable for an MVP.
* **Decision:** Decouple the stack across GitHub Pages (Frontend), Render with Docker (Backend), and Aiven (Managed MySQL).
* **Trade-offs:** 
  * *Pros:* Clear separation of concerns, independent scaling, and minimal operational overhead.
  * *Cons:* Introduces cross-origin (CORS) management, network latency across service boundaries, and distributed debugging across three provider dashboards.

*(For future decisions, see `/docs/adr/`)*

---

## 📂 Repository Structure

```text
sfrealtorleads/
├── .github/workflows/    # CI/CD pipelines for automated checks and deployment
├── app.sfrealtorleads/   # Core PHP backend, REST API, Docker config & Cron workers
├── sfrealtorleads/       # Static frontend landing page & client assets
├── .htaccess             # Apache routing and security headers configuration
└── README.md             # System documentation
```

---

## 🚀 Local Development (Quick Start)

### Prerequisites
* [Docker](https://docker.com) & Docker Compose
* Git

### Setup in 3 Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com
   cd sfrealtorleads
   ```

2. **Configure environment variables**
   ```bash
   cp app.sfrealtorleads/.env.example app.sfrealtorleads/.env
   # Update database credentials and SMTP keys in the .env file
   ```

3. **Spin up the containers**
   ```bash
   docker-compose up -d --build
   ```
   *The local API/App will be available at `http://localhost:8080`.*

---

## ⚙️ Operability, Configuration & Security

### Environment Variables

| Variable | Description | Required | Example |
| :--- | :--- | :---: | :--- |
| `DB_HOST` | Aiven MySQL host endpoint | Yes | `://aivencloud.com` |
| `DB_PORT` | Database connection port | Yes | `25060` |
| `DB_NAME` | Target schema name | Yes | `sfrealtorleads_db` |
| `DB_USER` | Database user with read/write privileges | Yes | `avnadmin` |
| `DB_PASS` | Database secret password | Yes | `********` |
| `SMTP_HOST` | Mail server for automated follow-ups | Yes | `://mailprovider.com` |

### Key Operational Considerations
* **Background Processing:** Automated follow-up campaigns rely on scheduled cron executions. Ensure the container's cron daemon is active or triggered via an external scheduler endpoint.
* **Cold Starts (MVP Caveat):** Because the backend runs on Render's managed tier, the first request after inactivity may experience a ~30-second cold start.
* **Security:** All external lead ingestion endpoints enforce input sanitization, CORS policies, and session/token validation for CRM routes.
