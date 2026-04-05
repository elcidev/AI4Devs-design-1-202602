# LTI - ATS Inteligente

# 🧠 LTI — AI-Powered Applicant Tracking System

---

## 1. Descripción del Sistema

**LTI ATS** es una plataforma SaaS de gestión del proceso de reclutamiento diseñada para startups y empresas de crecimiento rápido. Integra inteligencia artificial en cada etapa del funnel de contratación: desde la publicación de vacantes hasta la oferta final, automatizando tareas repetitivas y brindando insights accionables a recruiters y hiring managers.

El sistema centraliza la comunicación con candidatos, la evaluación técnica y cultural, la colaboración entre equipos y el análisis de métricas de hiring, todo desde una interfaz única, moderna y extensible vía API.

---

## 2. Valor Agregado y Ventajas Competitivas

| Diferenciador | Descripción |
|---|---|
| 🤖 **Screening con IA** | Evaluación automática de CVs con scoring semántico, no solo keywords |
| 💬 **Chatbot de candidato** | Asistente conversacional 24/7 que acompaña al candidato durante el proceso |
| 📊 **Analytics de hiring** | Dashboards con métricas de tiempo de cierre, fuentes de conversión y DEI |
| 🔗 **Integraciones nativas** | LinkedIn, GitHub, Calendly, Slack, Google Meet sin configuración compleja |
| 🧩 **Pipeline visual** | Kanban drag-and-drop con etapas personalizables por rol |
| ⚖️ **Scoring objetivo** | Rúbricas de evaluación compartidas que reducen el sesgo inconsciente |
| 🔒 **Compliance by design** | GDPR y CCPA integrados: consentimiento, retención y borrado automático de datos |

**Frente a competidores como Workable o Greenhouse**, LTI apunta a empresas que priorizan velocidad de implementación, precio accesible y una experiencia de candidato superior.

---

## 3. Funcionalidades Principales (por Prioridad)

### 🔴 P0 — Core (MVP)
1. **Gestión de vacantes** — Crear, publicar y archivar posiciones con formularios de solicitud configurables
2. **Pipeline Kanban** — Vista de candidatos por etapa con drag-and-drop
3. **Perfiles de candidatos** — Historial completo: CV, notas, evaluaciones, comunicaciones
4. **Portal de candidato** — Formulario de aplicación embebible y seguimiento de estado

### 🟠 P1 — Diferenciadores IA
5. **Screening automatizado con IA** — Score de afinidad CV ↔ Job Description con justificación
6. **Generación de JDs** — Draft de descripciones de puesto desde bullet points
7. **Asistente de entrevista** — Preguntas sugeridas basadas en el perfil del candidato
8. **Resumen de candidato** — Síntesis ejecutiva generada por IA para hiring managers

### 🟡 P2 — Colaboración y Eficiencia
9. **Evaluaciones estructuradas** — Formularios con rúbricas compartidos entre entrevistadores
10. **Notificaciones y recordatorios** — Alertas por Slack/email de candidatos sin acción
11. **Agendamiento integrado** — Sync con Google Calendar / Calendly
12. **Multi-user y roles** — Admin, Recruiter, Hiring Manager, Entrevistador

### 🟢 P3 — Analytics y Escala
13. **Dashboard de métricas** — Time-to-hire, conversion rate por etapa, fuentes de candidatos
14. **Reportes DEI** — Análisis de diversidad en el funnel
15. **API pública** — Webhooks e integraciones con HRIS (BambooHR, Workday)
16. **Multi-tenant** — Soporte para múltiples organizaciones con aislamiento de datos

---

## 4. Lean Canvas

| Bloque | Contenido |
|---|---|
| **Problema** | Reclutamiento manual lento, screening inconsistente, mala experiencia de candidato, datos dispersos entre email, hojas y herramientas |
| **Segmento de clientes** | Startups Series A–C, scale-ups tech, equipos de RRHH de 2–20 personas |
| **Propuesta de valor única** | El ATS que acompaña al candidato con IA y cierra posiciones 40% más rápido |
| **Solución** | Pipeline visual + screening IA + chatbot de candidato + analytics integrado |
| **Canales** | Product-led growth (freemium), LinkedIn Ads, partnerships con aceleradoras |
| **Flujo de ingresos** | SaaS mensual: Starter $99/mes (5 vacantes), Pro $299/mes (ilimitado), Enterprise custom |
| **Estructura de costos** | Infraestructura cloud, API LLM (OpenAI/Anthropic), equipo de producto e IA |
| **Métricas clave** | Time-to-hire, tasa de conversión por etapa, NPS candidato, MRR, churn |
| **Ventaja injusta** | Modelo de scoring semántico entrenado con datos propios + UX enfocada en candidato |

---

## 5. Casos de Uso

---

### UC-01: Screening Automático de Candidatos

**Actor principal:** Recruiter  
**Precondición:** Vacante publicada con Job Description estructurado

**Flujo:**
1. El sistema recibe una nueva aplicación (formulario o import de LinkedIn)
2. El motor de IA extrae entidades del CV (skills, experiencia, educación)
3. Se genera un score de afinidad (0–100) comparando perfil con requisitos del JD
4. El candidato es clasificado automáticamente en: `Auto-reject`, `Review`, `Fast-track`
5. El recruiter revisa los candidatos `Review` con el scoring y justificación visible
6. Aprueba o rechaza con un clic; el sistema envía email personalizado al candidato

**Postcondición:** Candidatos priorizados en el pipeline sin revisión manual de cada CV

---

### UC-02: Coordinación de Entrevista Técnica

**Actor principal:** Hiring Manager  
**Actor secundario:** Candidato, Entrevistador

**Flujo:**
1. Hiring Manager mueve al candidato a la etapa `Technical Interview`
2. El sistema sugiere 5 preguntas técnicas basadas en el perfil y el rol
3. Hiring Manager selecciona entrevistadores y envía invitación con slots disponibles
4. El candidato elige horario desde el portal (integración Calendly/Google Calendar)
5. Post-entrevista, cada entrevistador completa la rúbrica de evaluación en la plataforma
6. El sistema consolida scores y genera un resumen ejecutivo para decisión final

**Postcondición:** Evaluación documentada, trazable y libre de sesgos de memoria

---

### UC-03: Experiencia del Candidato con Chatbot

**Actor principal:** Candidato  
**Actor secundario:** Sistema IA (chatbot)

**Flujo:**
1. El candidato aplica a una vacante y recibe acceso a su portal personal
2. El chatbot saluda y confirma recepción de la aplicación
3. En cualquier momento, el candidato puede preguntar: *"¿En qué etapa estoy?"*, *"¿Cuándo tengo respuesta?"*
4. El chatbot responde con el estado actual del pipeline (sin exponer detalles internos)
5. Si el candidato es rechazado, el chatbot entrega feedback genérico y sugiere otras vacantes abiertas
6. Si avanza, el chatbot guía los próximos pasos (documentos requeridos, preparación)

**Postcondición:** Candidato informado en tiempo real, reduciendo emails de seguimiento al equipo de RRHH

---

## 6. Modelo de Datos

### Entidades y Atributos

```
Organization
├── id: UUID (PK)
├── name: String
├── slug: String (unique)
├── plan: Enum [starter, pro, enterprise]
└── created_at: DateTime

User
├── id: UUID (PK)
├── org_id: UUID (FK → Organization)
├── email: String (unique)
├── full_name: String
├── role: Enum [admin, recruiter, hiring_manager, interviewer]
├── avatar_url: String?
└── created_at: DateTime

Job
├── id: UUID (PK)
├── org_id: UUID (FK → Organization)
├── title: String
├── description_raw: Text
├── description_structured: JSONB   -- skills, requirements, nice-to-have
├── location: String
├── type: Enum [full_time, part_time, contract, remote]
├── status: Enum [draft, open, paused, closed]
├── owner_id: UUID (FK → User)
└── created_at: DateTime

Candidate
├── id: UUID (PK)
├── email: String
├── full_name: String
├── phone: String?
├── linkedin_url: String?
├── github_url: String?
├── resume_url: String?
├── resume_parsed: JSONB           -- skills, experience, education extraídos
└── created_at: DateTime

Application
├── id: UUID (PK)
├── job_id: UUID (FK → Job)
├── candidate_id: UUID (FK → Candidate)
├── stage: Enum [applied, screening, interview, offer, hired, rejected]
├── ai_score: Float?               -- 0.0 – 1.0
├── ai_classification: Enum [fast_track, review, auto_reject]?
├── source: Enum [direct, linkedin, referral, agency, other]
├── disqualified_at: DateTime?
├── disqualified_reason: String?
└── applied_at: DateTime

Evaluation
├── id: UUID (PK)
├── application_id: UUID (FK → Application)
├── evaluator_id: UUID (FK → User)
├── rubric: JSONB                  -- criterios y puntajes
├── overall_score: Integer         -- 1–5
├── recommendation: Enum [strong_yes, yes, no, strong_no]
├── notes: Text?
└── submitted_at: DateTime

Interview
├── id: UUID (PK)
├── application_id: UUID (FK → Application)
├── scheduled_at: DateTime
├── duration_minutes: Integer
├── type: Enum [phone, video, onsite, technical]
├── meeting_url: String?
└── status: Enum [scheduled, completed, cancelled, no_show]

Note
├── id: UUID (PK)
├── application_id: UUID (FK → Application)
├── author_id: UUID (FK → User)
├── content: Text
└── created_at: DateTime

AuditLog
├── id: UUID (PK)
├── org_id: UUID (FK → Organization)
├── actor_id: UUID (FK → User)
├── entity_type: String
├── entity_id: UUID
├── action: String
├── payload: JSONB
└── timestamp: DateTime
```

### Relaciones Clave

```
Organization    1 ──< User
Organization    1 ──< Job
Job             1 ──< Application
Candidate       1 ──< Application
Application     1 ──< Evaluation
Application     1 ──< Interview
Application     1 ──< Note
User            1 ──< Evaluation  (evaluator)
User            1 ──< Note        (author)
```

---

## 7. Arquitectura de Alto Nivel

### Descripción

LTI sigue una arquitectura **modular monolítica** en el backend (monolito modular), preparada para migración a microservicios cuando la escala lo justifique. El frontend es una **SPA React** con SSR ligero para el portal de candidatos (Next.js). Los servicios de IA corren de forma **asíncrona** mediante una cola de tareas para no bloquear el flujo principal.

```
┌─────────────────────────────────────────────────────────────────┐
│                         INTERNET                                │
└──────────────┬──────────────────────────────┬───────────────────┘
               │                              │
    ┌──────────▼──────────┐       ┌───────────▼──────────┐
    │   Web App (React)   │       │  Portal Candidato     │
    │   [app.lti.io]      │       │  (Next.js SSR)        │
    └──────────┬──────────┘       └───────────┬──────────┘
               │   HTTPS / REST + WS           │
    ┌──────────▼──────────────────────────────▼──────────┐
    │                   API Gateway                       │
    │              (Auth, Rate Limit, Routing)            │
    └──────────────────────┬──────────────────────────────┘
                           │
    ┌──────────────────────▼──────────────────────────────┐
    │              Backend — Modular Monolith              │
    │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌────────┐  │
    │  │ Jobs     │ │Candidates│ │ Pipeline │ │ Users  │  │
    │  │ Module   │ │ Module   │ │ Module   │ │ Module │  │
    │  └──────────┘ └──────────┘ └──────────┘ └────────┘  │
    │  ┌──────────┐ ┌──────────┐ ┌──────────┐             │
    │  │Analytics │ │ Notif.   │ │  IA      │             │
    │  │ Module   │ │ Module   │ │ Orchestr.│             │
    │  └──────────┘ └──────────┘ └────┬─────┘             │
    └──────────────────────────────────┼──────────────────┘
                                       │ async (BullMQ)
    ┌──────────────────────────────────▼──────────────────┐
    │                   AI Worker Service                  │
    │        (Resume parsing, scoring, JD generation)     │
    │              → OpenAI / Anthropic API               │
    └─────────────────────────────────────────────────────┘
               │                              │
    ┌──────────▼──────────┐       ┌───────────▼──────────┐
    │  PostgreSQL (RDS)   │       │   Redis (cache/queue) │
    └─────────────────────┘       └──────────────────────┘
               │
    ┌──────────▼──────────┐
    │   S3 (CVs, assets)  │
    └─────────────────────┘
```

**Stack tecnológico:**
- **Frontend:** React 18 + Vite, Next.js (portal candidato), TailwindCSS
- **Backend:** Node.js + Fastify (o NestJS), TypeScript
- **Base de datos:** PostgreSQL + Prisma ORM
- **Cola de tareas:** BullMQ + Redis
- **IA:** OpenAI GPT-4o / Anthropic Claude (via API)
- **Auth:** JWT + OAuth2 (Google, GitHub)
- **Storage:** AWS S3 para CVs y assets
- **Infra:** Railway / Render (early stage) → AWS ECS (escala)

---

## 8. Diagrama C4

### Nivel 1 — Contexto del Sistema

```
┌─────────────────────────────────────────────────────────────────┐
│                        LTI ATS System                           │
│                                                                 │
│   [Recruiter / HM]──────► Gestiona vacantes, candidatos,       │
│                           evaluaciones y reportes               │
│                                                                 │
│   [Candidato]───────────► Aplica, consulta estado y            │
│                           se comunica vía chatbot               │
│                                                                 │
│   Usa: ──► OpenAI/Anthropic (IA)                               │
│            Google Calendar (agendamiento)                       │
│            Slack (notificaciones)                               │
│            LinkedIn (sourcing)                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

### Nivel 2 — Contenedores

```
┌─────────────────────────────────────────────────────────────────────┐
│                            LTI ATS                                  │
│                                                                     │
│  ┌─────────────────┐      ┌──────────────────┐                      │
│  │  Web App        │      │  Candidate Portal │                      │
│  │  React SPA      │      │  Next.js SSR      │                      │
│  │  (Equipo RRHH)  │      │  (Candidatos)     │                      │
│  └────────┬────────┘      └────────┬──────────┘                      │
│           │  REST/WS               │  REST                           │
│  ┌────────▼────────────────────────▼──────────┐                      │
│  │           API Backend (Fastify/NestJS)      │                      │
│  │           - JWT Auth + RBAC                 │                      │
│  │           - REST API + WebSocket            │                      │
│  └────────┬────────────────────────┬──────────┘                      │
│           │                        │                                 │
│  ┌────────▼────────┐    ┌──────────▼──────────┐                      │
│  │  PostgreSQL     │    │  AI Worker Service   │                      │
│  │  (datos core)   │    │  BullMQ + LLM API    │                      │
│  └─────────────────┘    └─────────────────────┘                      │
│  ┌──────────────────┐   ┌──────────────────────┐                     │
│  │  Redis           │   │  S3                  │                     │
│  │  (cache/queue)   │   │  (CVs / assets)      │                     │
│  └──────────────────┘   └──────────────────────┘                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

### Nivel 3 — Componentes del API Backend

```
┌──────────────────────────────────────────────────────────────────┐
│                     API Backend (NestJS)                         │
│                                                                  │
│  ┌─────────────┐  ┌─────────────┐  ┌──────────────────────────┐ │
│  │ AuthModule  │  │ UsersModule │  │      JobsModule           │ │
│  │ - JWT guard │  │ - CRUD user │  │ - Create/publish jobs     │ │
│  │ - OAuth2    │  │ - Roles     │  │ - JD generator (IA)       │ │
│  │ - Sessions  │  │ - Permisos  │  │ - Job analytics           │ │
│  └─────────────┘  └─────────────┘  └──────────────────────────┘ │
│                                                                  │
│  ┌─────────────────────┐  ┌──────────────────────────────────┐  │
│  │  CandidatesModule   │  │       PipelineModule             │  │
│  │  - Ingesta CVs      │  │  - Kanban stages CRUD            │  │
│  │  - Parse + enrich   │  │  - Stage transitions             │  │
│  │  - Dedup por email  │  │  - Audit trail                   │  │
│  └─────────────────────┘  └──────────────────────────────────┘  │
│                                                                  │
│  ┌──────────────────┐  ┌─────────────┐  ┌────────────────────┐  │
│  │   AIModule       │  │ NotifModule │  │  AnalyticsModule   │  │
│  │ - Score queue    │  │ - Email     │  │  - Métricas hire   │  │
│  │ - Classify CVs   │  │ - Slack     │  │  - Funnel conv.    │  │
│  │ - Interview Qs   │  │ - WebSocket │  │  - DEI reports     │  │
│  │ - Chatbot events │  │ - Templates │  │  - Export CSV      │  │
│  └──────────────────┘  └─────────────┘  └────────────────────┘  │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │               Shared Infrastructure Layer                │    │
│  │   Database (Prisma ORM) | Logger | Config | Events Bus  │    │
│  └──────────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────────┘
```

---

*Documento generado para LTI — versión 1.0 · Confidencial*

