<p align="center">
  <img src="frontend/src/assets/luminaLogo.png" alt="Lumina Skin" width="260">
</p>

<h1 align="center">Lumina Skin API</h1>

<p align="center">
  <strong>Cosmetic analysis with AI, deterministic recommendation and complete catalog management.</strong>
</p>

<p align="center">
  A full stack application built to transform information about the skin into a structured product analysis and recommendation experience.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-v4.0.0-6C63FF?style=flat-square" alt="Version">
  <img src="https://img.shields.io/badge/tests-59%20passing-brightgreen?style=flat-square" alt="Tests">
  <img src="https://img.shields.io/badge/Python-FastAPI-009688?style=flat-square" alt="FastAPI">
  <img src="https://img.shields.io/badge/React-TypeScript-3178C6?style=flat-square" alt="React TypeScript">
  <img src="https://img.shields.io/badge/database-SQLite-003B57?style=flat-square" alt="SQLite">
  <img src="https://img.shields.io/badge/AI-Multi--provider-orange?style=flat-square" alt="AI">
</p>

<p align="center">
  <a href="#-overview">Overview</a> •
  <a href="#-how-it-works">How it works</a> •
  <a href="#-features">Features</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#-running-locally">Installation</a> •
  <a href="#-quality-and-validation">Validation</a>
</p>

---

## ✨ Overview

**Lumina Skin** was born as a cosmetic analysis API and evolved into a full stack application composed of three independent parts:

| Component          | Role                                                                   |
| ------------------- | ----------------------------------------------------------------------- |
| **FastAPI API**     | Processes analyses, catalog, recommendations, orders and business rules |
| **Lumina Frontend** | Demonstrates the complete experience for the end user                   |
| **Skin Admin**      | Allows administering catalog, images, imports and orders            |

The core of the project is the **API**.
The frontend and the administrative panel are independent HTTP clients and can be replaced by other interfaces.

> **AI interprets. The API decides.**
>
> AI models help transform a photograph or textual description into structured information about the skin.
> The choice of products remains the responsibility of deterministic and testable rules in the backend.

This avoids leaving all the recommendation logic in the hands of a generative model.

---

## 🧠 How it works

The user can start the analysis in three ways:

* 📷 send a photograph;
* ✍️ describe skin characteristics;
* 🎯 directly provide an already known profile, without using AI.

```mermaid
flowchart LR
    U["User"] --> F["Lumina Frontend"]
    A["Administrator"] --> ADM["Skin Admin"]

    F --> API["FastAPI"]
    ADM --> API

    API --> AI["Gemini / OpenAI / Claude"]
    API --> ENGINE["Recommendation engine"]
    API --> DB["SQLite"]
    API --> MEDIA["Media"]

    AI --> PROFILE["Structured profile"]
    PROFILE --> ENGINE
    ENGINE --> PRODUCTS["Compatible products"]
```

### Recommendation flow

```text
Photo / text / profile
        │
        ▼
Skin characteristics
        │
        ▼
API validation
        │
        ▼
Deterministic rules
        │
        ▼
Compatible products
```

AI **does not directly choose the products**.

It acts in interpreting unstructured information. After that, the backend takes control of the decision.

---

## 🚀 Features

### 🔬 Skin analysis

* analysis by photograph;
* analysis by textual description;
* profile provided directly without using AI;
* handling of insufficient information;
* validation of out-of-domain content;
* combination of information between photograph and text;
* confirmation when different sources present divergent results;
* protection against inappropriate images;
* processing and sanitization of images before sending them to the AI provider.

### 🧴 Product recommendation

* recommendation based on the identified profile;
* deterministic and reproducible rules;
* products filtered by availability and compatibility;
* organization by categories;
* compatibility justifications;
* prices and availability queried directly in the backend.

### 📦 Catalog

* product registration;
* editing;
* search and filters;
* logical activation and deactivation;
* inventory control;
* categories;
* compatible skin types;
* indication for sensitive skin;
* indication for pimples;
* product images;
* automatic media storage and processing.

### 📥 Bulk import

Skin Admin also offers catalog import through:

* CSV;
* XLSX;
* structured text with AI assistance.

Every import has a **preview step before confirmation**.

### 🧾 Demonstration orders

The frontend allows assembling a product routine and recording demonstration orders.

The backend:

* recalculates prices;
* checks availability;
* maintains history;
* uses customer identifiers;
* works with consent;
* allows deleting the history;
* has a retention policy.

> The project does not implement real payment.

---

## 🖥️ Lumina Frontend

Application created to demonstrate how the API can be used in a real user-facing experience.

**Technologies:**

* React;
* TypeScript;
* Vite;
* Tailwind CSS;
* Motion.

Among the available flows are:

* choice of analysis type;
* photograph upload;
* textual analysis;
* manual profile;
* viewing results;
* recommendations;
* routine creation;
* demonstration orders;
* history.

---

## ⚙️ Skin Admin

Administrative panel executed directly in the browser.

**Technologies:**

* React;
* TypeScript;
* Vite;
* Ant Design.

It allows:

* managing products;
* searching and filtering the catalog;
* changing inventory;
* registering and replacing images;
* activating and deactivating products;
* importing products in bulk;
* reviewing import previews;
* querying demonstration orders.

The panel communicates exclusively with the API through the variable:

```env
VITE_API_URL=http://127.0.0.1:8000
```

AI provider credentials and settings **never stay in the frontend or in the administrative panel**.

---

## 🏗️ Architecture

```text
api-analise-pele/
│
├── main.py                     # FastAPI application
├── config.py                   # Settings
├── models.py                   # Pydantic models
├── database.py                 # SQLite connection
├── services.py                 # Recommendation rules
├── ai_service.py               # AI orchestration
├── ai_providers.py             # Gemini/OpenAI/Claude providers
├── order_service.py            # Order rules
├── product_image_service.py    # Image processing
├── catalog_import_service.py   # Catalog import
│
├── routers/
│   ├── analise.py
│   ├── geral.py
│   ├── produtos.py
│   ├── recomendacoes.py
│   ├── importacao.py
│   └── pedidos.py
│
├── frontend/                   # Lumina public interface
├── admin/                      # Skin Admin
├── media/                      # Catalog images
├── tests/                      # Automated tests
├── docs/                       # Complementary documentation
│
├── criar_banco.py
├── popular_catalogo.py
├── requirements.txt
├── requirements-dev.txt
└── CHANGELOG.md
```

---

## 🛠️ Stack

| Area                         | Technologies                                   |
| ---------------------------- | --------------------------------------------- |
| **Backend**                  | Python, FastAPI, Pydantic, Uvicorn            |
| **Database**                    | SQLite                                        |
| **AI**                       | Gemini, OpenAI and Anthropic Claude             |
| **Image processing** | Pillow                                        |
| **Frontend**                 | React, TypeScript, Vite, Tailwind CSS, Motion |
| **Admin**                    | React, TypeScript, Vite, Ant Design           |
| **Tests**                   | Pytest                                        |
| **CI**                       | GitHub Actions                                |

---

## 🧪 Quality and validation

Version `4.0.0` was validated before publication.

| Validation                       | Result                |
| ------------------------------- | ------------------------ |
| Backend automated tests | ✅ **59 tests passing** |
| Python compilation               | ✅                        |
| Lumina Frontend build        | ✅                        |
| Skin Admin build             | ✅                        |
| TypeScript                      | ✅                        |
| Git whitespace validation  | ✅                        |
| GitHub Actions                  | ✅ Configured            |

The repository also has a CI workflow that runs validations automatically.

```text
.github/workflows/ci.yml
```

To run the tests locally:

```powershell
python -m pytest -v --basetemp=.pytest-build-temp
```

More information:

[docs/RELATORIO_VALIDACAO.md](docs/RELATORIO_VALIDACAO.md)

---

## 💻 Running locally

### Requirements

Before starting, have installed:

* Python 3.12 or higher;
* Node.js LTS;
* npm.

<details>
<summary><strong>1. Start the API</strong></summary>

<br>

At the project root:

```powershell
python -m venv .venv
```

Activate the virtual environment:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install the dependencies:

```powershell
python -m pip install -r requirements-dev.txt
```

Create your configuration file:

```powershell
Copy-Item .env.example .env
```

Create the database:

```powershell
python criar_banco.py
```

Optionally, load the fictitious catalog:

```powershell
python popular_catalogo.py --aplicar
```

Start the API:

```powershell
uvicorn main:app --reload
```

API:

```text
http://127.0.0.1:8000
```

Swagger:

```text
http://127.0.0.1:8000/docs
```

</details>

<details>
<summary><strong>2. Start the Lumina Frontend</strong></summary>

<br>

In another terminal:

```powershell
cd frontend
npm install
Copy-Item .env.example .env
npm run dev
```

Vite will display in the terminal the local address used.

</details>

<details>
<summary><strong>3. Start Skin Admin</strong></summary>

<br>

With the API already running:

```powershell
cd admin
npm install
Copy-Item .env.example .env
npm run dev
```

Configure:

```env
VITE_API_URL=http://127.0.0.1:8000
```

</details>

---

## 🤖 AI providers

The API supports multiple providers.

```env
AI_PROVIDER=gemini

GEMINI_API_KEY=
OPENAI_API_KEY=
ANTHROPIC_API_KEY=
```

Only the key corresponding to the active provider is necessary.

It is also possible to configure the models through the variables:

```env
GEMINI_MODEL=
OPENAI_MODEL=
ANTHROPIC_MODEL=
```

> Catalog, direct profile and deterministic recommendations continue to work without an AI key.

---

## 🔌 Main routes

<details>
<summary><strong>View endpoints</strong></summary>

<br>

| Method   | Endpoint                         | Function                    |
| -------- | -------------------------------- | ------------------------- |
| `GET`    | `/status`                        | API status and version    |
| `GET`    | `/produtos`                      | Listing and filters        |
| `POST`   | `/produto`                       | Product registration       |
| `PATCH`  | `/produto/{id}`                  | Update or reactivation |
| `DELETE` | `/produto/{id}`                  | Logical deactivation        |
| `POST`   | `/produtos/imagem`               | Image upload          |
| `DELETE` | `/produtos/imagem`               | Image removal         |
| `POST`   | `/produtos/importacao/arquivo`   | CSV/XLSX preview           |
| `POST`   | `/produtos/importacao/ia`        | Preview through AI      |
| `POST`   | `/produtos/importacao/confirmar` | Confirms import       |
| `POST`   | `/perfil-pele`                   | Profile without AI             |
| `POST`   | `/analise-texto`                 | Textual analysis           |
| `POST`   | `/analise-foto`                  | Photograph analysis     |
| `POST`   | `/recomendacoes`                 | Recommendations             |
| `POST`   | `/pedidos`                       | Demonstration order      |
| `GET`    | `/pedidos/historico`             | History                 |
| `DELETE` | `/pedidos/historico`             | History deletion     |
| `GET`    | `/admin/pedidos`                 | Administrative query   |

The complete contract can be explored through Swagger:

```text
http://127.0.0.1:8000/docs
```

</details>

---

## 🔐 Security and privacy

The project was developed as a technical demonstration and academic application.

Some important decisions:

* photographs used in analyses are not stored by the project;
* images are processed and sanitized before sending;
* AI keys remain exclusively in the backend;
* `.env` must not be sent to Git;
* administrative operations are intended for the local environment;
* `APP_ENV=production` restricts sensitive administrative operations;
* CORS is not used as an authentication mechanism.

For commercial use, the administrative panel would require authentication, authorization, auditing and additional security mechanisms.

More details:

[docs/PRIVACIDADE_E_LIMITES.md](docs/PRIVACIDADE_E_LIMITES.md)

---

## ⚠️ Project limits

Lumina Skin is a **technical demonstration of cosmetic analysis**.

It:

* does not perform medical diagnosis;
* does not replace dermatologists or other health professionals;
* does not process real payments;
* uses SQLite and local storage;
* was designed for local execution and demonstration in a single instance.

For multiple replicas or commercial use, it would be recommended to migrate storage to a server database and a dedicated object service.

---

## 📚 Documentation

The [`docs/`](docs/) folder contains additional materials about:

* architecture decisions;
* catalog import;
* privacy and limits;
* application validation;
* integration with the API;
* project tutorials.

See also:

[CHANGELOG.md](CHANGELOG.md)

---

## 🏷️ Version

### `v4.0.0`

Version 4 represents the closing of the project's current architecture:

* FastAPI API;
* Lumina Frontend;
* Skin Admin web;
* multiple AI providers;
* advanced import;
* demonstration orders;
* automated tests;
* documentation;
* CI.

The application remains **100% web**, executed locally through the browser and VS Code.

---

## 👨‍💻 Author

**Gabriel Almeida**

Developed as a study project, technical evolution and portfolio in software development.

<p>
  <a href="https://github.com/GabrielJalmeida">
    <img src="https://img.shields.io/badge/GitHub-GabrielJalmeida-181717?style=flat-square&logo=github" alt="GitHub">
  </a>
</p>

---

<p align="center">
  <strong>Lumina Skin API · v4.0.0</strong>
</p>

<p align="center">
  AI to interpret. Engineering to decide.
</p>
