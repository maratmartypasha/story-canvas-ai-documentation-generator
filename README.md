# StoryCanvas: AI-Driven Multi-Format Documentation Generator

StoryCanvas is a web application that turns a plain-language project description into structured software documentation: **user stories**, **HTML mockups and PlantUML wireframes**, and **Gherkin (BDD) test scenarios**. Users can review, edit and export all of them in one place.

> **Team project.** Built by a team of 6 for the *Software Development (Pembangunan Perangkat Lunak) Theory & Practicum* course, Information Systems, Universitas Airlangga (Aug–Dec 2025).
> Original team repository: [AgileSoftDev-2025/Story-Canvas-web](https://github.com/AgileSoftDev-2025/Story-Canvas-web).
> This repository holds a cleaned copy of the final version (December 2025) for my portfolio. My own part is listed under [My contributions](#my-contributions).

---

## Features

- **Project input form**: collects the main goal, user roles, features, flow, scope and extra notes.
- **NLP analysis and domain detection** with spaCy.
- **RAG pattern retrieval**: finds similar project patterns in a ChromaDB vector store (Sentence Transformers embeddings).
- **User story generation** with an LLM (IBM Granite 3.3 8B Instruct via Replicate). Stories follow the INVEST criteria and include acceptance criteria.
- **Wireframe pipeline**: user stories → HTML mockups → Creole → PlantUML Salt → PNG, with HTML preview and code views.
- **Gherkin scenario generation** (Given–When–Then) for each user story.
- **Review and edit loop**: accept or edit stories, wireframes and scenarios before moving on.
- **Export** as TXT, PNG or a single ZIP package.
- **History**: search, rename, delete and re-export past projects.
- **Authentication** with JWT (sign up, sign in, log out).

## Results

A quantitative evaluation on 15 software projects, reported in the team's draft manuscript ([docs/StoryCanvas_Draft_Paper.pdf](docs/StoryCanvas_Draft_Paper.pdf)), found:

| Metric | Result |
|---|---|
| Generation success rate | 100% |
| Average quality score | 4.1 / 5.0 |
| Reduction in documentation time | 76.3% |
| User stories meeting INVEST criteria | 92.8% |
| Consistency improvement from RAG | 17.7% |

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 19, React Router 7, TypeScript, Vite 6, Tailwind CSS 4 |
| Backend | Django 4.2, Django REST Framework 3.14, Simple JWT, PostgreSQL |
| AI / NLP | spaCy, Sentence Transformers, ChromaDB, Replicate API (IBM Granite 3.3 8B Instruct) |
| Diagrams | PlantUML (Salt) |

## My contributions

**Marat Martypasha, Full Stack Developer**

- Built the **project input page** (frontend) where users describe their project.
- Built the **project CRUD API** in Django REST Framework.
- Responsible for the **database models and migrations** and the **real-time features**.
- Wrote **Chapter 5 (Non-functional Requirements)** of the SRS and the **Conclusion** of the draft manuscript, and helped with validation, investigation and data curation for the manuscript.

## Team

| Member | Software | Documentation |
|---|---|---|
| Raditya Fadhlurrahman | Lead integration (auth, project input, user story, wireframe, scenario, import/export); wireframe editor and wireframe generation API; API integration testing | Manuscript: Results |
| Betari Safira Rachmanda | UI design for the whole website; login, sign-up and history/dashboard pages; auth, user management and history APIs | Manuscript: Introduction; SRS Chapter 3; User Guide |
| Salsabila Ikasyah Ramadhani | Landing, About and export preview pages; import/export API | Manuscript: Literature Review; SRS Chapter 4 |
| **Marat Martypasha** | Project input page; project CRUD API; database models and migrations; real-time features | Manuscript: Conclusion; SRS Chapter 5 |
| Adnan Nabil Hidayatullah | Scenario management page and scenario generation API; navigation and layout | Manuscript: Methods; SRS Chapter 1 |
| Muhammad Abin Maulana | User story review page and user story generation API (core AI engine) | Manuscript: Discussion; SRS Chapter 2 |

## Documentation

- [Software Requirements Specification (SRS)](docs/StoryCanvas_SRS.pdf), IEEE 830 format
- [User Guide](docs/StoryCanvas_User_Guide.pdf)
- [Draft scientific manuscript](docs/StoryCanvas_Draft_Paper.pdf), *STORYCANVAS: An AI-Driven Multi-Format Documentation Generation Framework* (draft, not yet published)

## Repository structure

```
├── backend/                  Django REST API
│   ├── StoryCanvas/          project settings and URLs
│   ├── stories/              main app: models, views, serializers, generators
│   │   └── utils/            user story, wireframe, Salt/PlantUML and scenario generators
│   └── project_rag_store/    ChromaDB vector store with project patterns
├── frontend/                 React Router + TypeScript app
│   └── app/                  routes, pages, components and API services
└── docs/                     SRS, user guide and draft manuscript
```

## Running locally

**Requirements:** Python 3.9+, Node.js 18+, PostgreSQL, and a Replicate API token.

### Backend

```bash
cd backend
python -m venv venv
venv\Scripts\activate            # Windows  (macOS/Linux: source venv/bin/activate)
pip install -r requirement.txt
pip install djangorestframework-simplejwt   # used in settings.py but not listed in requirement.txt
```

Create `backend/.env`:

```env
DB_NAME=storycanvas
DB_USER=postgres
DB_PASSWORD=your-db-password
DB_HOST=localhost
DB_PORT=5432
SECRET_KEY=your-django-secret-key
DEBUG=True
REPLICATE_API_TOKEN=your-replicate-token
```

Then run:

```bash
python manage.py migrate
python manage.py runserver
```

The API runs at `http://127.0.0.1:8000/api`.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

The app runs at `http://localhost:5173`.

> Never commit your `.env` file or API tokens. They are excluded by `.gitignore`.
