<div align="center">
 
<img src="https://capsule-render.vercel.app/api?type=waving&height=250&color=0:071A2B,30:0E7490,65:8057FF,100:FF718D&text=Eng.%20Mohamed%20Dahir%20Ahmed&fontSize=48&fontColor=F5F7FF&fontAlignY=35&desc=Full-stack%20software%20engineer%20%E2%80%A2%20Live%20systems%20in%20East%20Africa&descSize=18&descAlignY=57&animation=twinkling" alt="Eng. Mohamed Dahir Ahmed, full-stack software engineer" width="100%"/>
 
<a href="https://soomaalict.kesug.com">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=21&duration=3000&pause=1000&color=14D9D0&center=true&vCenter=true&multiline=false&width=820&lines=I+build+business+software%2C+from+the+database+to+the+mobile+app.;Hospitality+and+utility+systems%2C+live+in+East+Africa.;Offline-first.+Multi-tenant.+Secure+by+design.;Remix+%E2%80%A2+TypeScript+%E2%80%A2+Go+%E2%80%A2+PostgreSQL+%E2%80%A2+RxDB;From+requirements+to+deployment%2C+training+and+support." alt="Typing introduction"/>
</a>
 
<br/>
 
<a href="https://soomaalict.kesug.com"><img src="https://img.shields.io/badge/Portfolio-soomaalict.kesug.com-14D9D0?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"/></a>
<a href="https://wa.me/252612926725"><img src="https://img.shields.io/badge/WhatsApp-Message%20me-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp"/></a>
<a href="mailto:yare9962@gmail.com"><img src="https://img.shields.io/badge/Email-yare9962%40gmail.com-8057FF?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
 
<img src="https://img.shields.io/badge/Based%20in-Mogadishu%2C%20Somalia-FF718D?style=flat-square&logo=googlemaps&logoColor=white" alt="Mogadishu, Somalia"/>
<img src="https://img.shields.io/badge/Building%20since-2020-0E7490?style=flat-square" alt="Building since 2020"/>
<img src="https://img.shields.io/badge/Best%20Project%20Award-UNISO%202024-DAA520?style=flat-square" alt="Best Project Award, UNISO 2024"/>
<img src="https://img.shields.io/badge/Speaks-Somali%20%7C%20Arabic%20%7C%20English-B18CFF?style=flat-square" alt="Languages"/>
 
</div>
 
---
 
## 👋 About me
 
I'm a **full-stack software engineer** in Mogadishu. Since **2020** I have taken client systems from the first requirement to live operation: design, development, testing, deployment, training and support.
 
Today I build **multi-tenant SaaS platforms** with Remix, strict TypeScript and PostgreSQL, with an **offline-first sync layer** in Go and RxDB, so staff keep working when the internet goes down.
 
> Good software is not only about writing code. It is about solving the right problem, and building a system people can depend on on a Monday morning.
 
<table>
<tr>
<td valign="top" width="50%">
 
### 🟢 Live now
- **Hospitality platform**, live in **East Africa** and used by many companies
- **Utility app**, used by service branches and **electricity companies**
 
</td>
<td valign="top" width="50%">
 
### 🛠️ Building
- **ROBLE**, a business operating system for companies that sell products
- **Diini**, Arabic books with spoken Somali explanations
 
</td>
</tr>
</table>
 
---
 
## 🔄 How I work
 
```mermaid
flowchart LR
    A["🧭 Requirements"] --> B["📐 System design"]
    B --> C["⌨️ Build"]
    C --> D["🧪 Test and QA"]
    D --> E["🚀 Deploy"]
    E --> F["🎓 Train users"]
    F --> G["🛟 Support"]
    G -. feedback .-> A
    classDef s fill:#0B1020,stroke:#14D9D0,color:#F5F7FF,stroke-width:2px
    class A,B,C,D,E,F,G s
```
 
---
 
## 🚀 What I build
 
| Project | Status | What it is | Stack |
|---|:---:|---|---|
| **Hospitality Platform** | 🟢 Live | Online and offline, several apps in one monorepo. Rooms, guests, complaints, staff and subscription plans for many properties from one codebase. | Remix · TypeScript · PostgreSQL · Prisma · Go · RxDB · PM2 |
| **Utility App** | 🟢 Live | Meter reading, billing and payments for service branches and electricity companies | Android · Python · Flask |
| **ROBLE** | 🟡 In development | A business operating system for companies that sell products: workspaces, branches, staff, offline work | TypeScript · PostgreSQL · Prisma · Go · RxDB |
| **Offline Sync Relay** | ⚙️ Core service | Staff keep recording without internet. Data syncs on its own when the connection returns. | Go 1.24 · Echo v4 · SQLite · RxDB |
| **Secure Authentication** | ⚙️ Core module | One sign-in shared by every product: cookie sessions, MFA, trusted devices | TypeScript · Radix UI |
| **Award-winning mobile app** | 🏆 UNISO 2024 | Best Project in Mobile Application, Faculty of Engineering and Computer Science | Android · MVVM · REST · Payment gateway |
| **Diini Library** | 🟡 In development | Reading app where the text highlights in step with the audio | Flutter · Dart · SQLite |
 
---
 
## 🧭 Architecture of my platforms
 
### The monorepo
 
```mermaid
flowchart TB
    subgraph MONO ["📦 pnpm monorepo, deployed on Linux with PM2"]
        direction TB
        subgraph APPS ["Apps"]
            direction LR
            WEB["🖥️ Hospitality web app<br/>Remix + strict TypeScript"]
            RELAY["⚡ Offline sync relay<br/>Go + Echo v4"]
            MORE["➕ More apps<br/>same codebase"]
        end
        subgraph SHARED ["Shared"]
            direction LR
            AUTH["🔐 Auth module<br/>sessions · MFA · trusted devices"]
            UI["🎨 UI<br/>Tailwind 4 · Radix · shadcn/ui"]
        end
    end
    WEB --> PG[("🐘 PostgreSQL<br/>Prisma")]
    RELAY --> SQ[("SQLite<br/>Bun ORM")]
    DEV["📱 Staff devices<br/>RxDB, offline"] <--> RELAY
    AUTH -.-> WEB
    AUTH -.-> MORE
    UI -.-> WEB
 
    classDef app fill:#0B1020,stroke:#14D9D0,color:#F5F7FF,stroke-width:2px
    classDef sh fill:#1a1236,stroke:#B18CFF,color:#F5F7FF,stroke-width:2px
    classDef db fill:#0f2e2b,stroke:#45C8F5,color:#F5F7FF,stroke-width:2px
    class WEB,RELAY,MORE,DEV app
    class AUTH,UI sh
    class PG,SQ db
```
 
### Two ways I keep client data apart
 
<table>
<tr>
<td width="50%" valign="top">
 
**Hospitality platform: one schema per client**
 
```mermaid
flowchart TD
    REQ(["Request<br/>from Property A"]) --> GATE{"Tenant<br/>resolver"}
    GATE -->|"allowed"| A[("schema<br/>property_a")]
    GATE -. "never" .-> B[("schema<br/>property_b")]
    GATE -. "never" .-> C[("schema<br/>property_c")]
    classDef ok fill:#0f2e2b,stroke:#14D9D0,color:#F5F7FF,stroke-width:2px
    classDef no fill:#2a1420,stroke:#FF718D,color:#F5F7FF
    class A ok
    class B,C no
```
 
<sub>Isolation in the database, and simpler per-client backup.</sub>
 
</td>
<td width="50%" valign="top">
 
**ROBLE: one database, Row-Level Security**
 
```mermaid
flowchart TD
    U(["User"]) --> AU["Authentication"]
    AU --> MB["Business membership"]
    MB --> PM["Permission checks"]
    PM --> TC["Tenant context"]
    TC --> DB[("PostgreSQL<br/>Row-Level Security")]
    classDef s fill:#0B1020,stroke:#8057FF,color:#F5F7FF,stroke-width:2px
    classDef d fill:#0f2e2b,stroke:#45C8F5,color:#F5F7FF,stroke-width:2px
    class AU,MB,PM,TC s
    class DB d
```
 
<sub>Every query is filtered by the database itself. In development.</sub>
 
</td>
</tr>
</table>
 
### Offline-first sync
 
```mermaid
sequenceDiagram
    autonumber
    actor S as Staff
    participant D as Device app (RxDB)
    participant Q as Pending changes
    participant R as Go relay (Echo + SQLite)
    S->>D: Record a booking or payment
    D->>Q: Save locally, add to queue
    Note over D,R: 📴 Internet is down, work continues
    S->>D: Keep working
    D->>Q: More changes queued
    Note over D,R: 📶 Connection returns
    Q->>R: Push queued changes
    R-->>D: Confirm and send updates
    D-->>S: Every open screen updates live
```
 
### Secure sign-in
 
```mermaid
sequenceDiagram
    actor U as User
    participant A as App
    participant M as Auth module
    U->>A: Email and password
    A->>M: Check credentials
    M-->>U: Ask for one-time code (MFA)
    U->>M: Enter code
    M->>M: Is this a trusted device?
    M-->>A: Secure cookie session
    A-->>U: ✅ Signed in
```
 
### Utility app
 
```mermaid
flowchart TB
    subgraph FIELD ["📱 Android app"]
        direction LR
        L["Login"] --> MR["Meter reading"]
        MR --> BL["Billing"]
        BL --> PY["Payments"]
        PY --> SR["Search and reports"]
    end
    FIELD <--> API["🐍 Python Flask API"]
    API --> OPS(["🏢 Service branches<br/>⚡ Electricity companies"])
    classDef s fill:#0B1020,stroke:#14D9D0,color:#F5F7FF,stroke-width:2px
    classDef e fill:#1a1236,stroke:#FF718D,color:#F5F7FF,stroke-width:2px
    class L,MR,BL,PY,SR,API s
    class OPS e
```
 
---
 
## 🧠 Engineering focus
 
<table>
<tr>
<td width="50%" valign="top">
 
**⚙️ Backend and data**
- API design and integration
- PostgreSQL, Prisma, SQLite, RxDB
- Go services with Echo
- Authentication and authorization
- Multi-tenant architecture
- Offline-first synchronisation
 
</td>
<td width="50%" valign="top">
 
**📱 Web and mobile**
- Remix, React and strict TypeScript
- Tailwind CSS, Radix UI, shadcn/ui
- Android with MVVM and REST APIs
- Flutter and Dart
- Payment gateway integration
- UI and UX implementation
 
</td>
</tr>
<tr>
<td width="50%" valign="top">
 
**🏢 Business systems**
- Hospitality and property operations
- Billing and utility systems
- Inventory and POS workflows
- Branches, staff and roles
- Receipt printers and POS devices
 
</td>
<td width="50%" valign="top">
 
**🧪 Engineering practice**
- Requirements and system design
- Database modelling
- Structured QA reviews with acceptance criteria
- Linux, Git, PM2 deployments
- Training, documentation and support
 
</td>
</tr>
</table>
 
---
 
## 🧰 Tech stack
 
<div align="center">
 
<img src="https://skillicons.dev/icons?i=ts,js,go,python,dart,kotlin,java,php,html,css&perline=10" alt="Languages"/>
<br/><br/>
<img src="https://skillicons.dev/icons?i=react,tailwind,nodejs,flask,flutter,androidstudio,postgres,prisma,sqlite,mysql&perline=10" alt="Frameworks and data"/>
<br/><br/>
<img src="https://skillicons.dev/icons?i=git,github,linux,ubuntu,vscode,docker,figma,ps,ai&perline=10" alt="Tools and design"/>
 
<br/>
 
![Remix](https://img.shields.io/badge/Remix-000000?style=flat-square&logo=remix&logoColor=white)
![Echo](https://img.shields.io/badge/Go_Echo_v4-00ADD8?style=flat-square&logo=go&logoColor=white)
![RxDB](https://img.shields.io/badge/RxDB-8D1F89?style=flat-square)
![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-000000?style=flat-square&logo=shadcnui&logoColor=white)
![Radix UI](https://img.shields.io/badge/Radix_UI-161618?style=flat-square&logo=radixui&logoColor=white)
![pnpm](https://img.shields.io/badge/pnpm_monorepo-F69220?style=flat-square&logo=pnpm&logoColor=white)
![PM2](https://img.shields.io/badge/PM2-2B037A?style=flat-square&logo=pm2&logoColor=white)
 
</div>
 
---
 
## 🛤️ My journey
 
```mermaid
flowchart LR
    A["📖 2012 to 2020<br/>Islamic and Arabic<br/>sciences"] --> B["💼 2020<br/>First client<br/>projects"]
    B --> C["🏆 2024<br/>Best Project<br/>UNISO"]
    C --> D["🎓 2025<br/>B.Sc. Computer Science<br/>CGPA 3.41"]
    D --> E["🧑‍💻 2025<br/>Full-stack internship<br/>Taskplete ICT"]
    E --> F["🟢 Now<br/>Live systems in<br/>East Africa"]
    classDef n fill:#0B1020,stroke:#14D9D0,color:#F5F7FF,stroke-width:2px
    classDef now fill:#14313a,stroke:#FF718D,color:#F5F7FF,stroke-width:2px
    class A,B,C,D,E n
    class F now
```
 
| | |
|---|---|
| 🎓 **Education** | B.Sc. Computer Science, University of Somalia (2021 to 2025). CGPA 3.41 / 4.00, Grade A. Final semester 3.75. |
| 🏆 **Recognition** | Best Project, Mobile Application, UNISO, July 2024. Letter of recommendation from the Dean of Student Affairs, 2025. |
| 💼 **Experience** | Full-stack software engineer since 2020. Full-stack developer internship, Taskplete ICT, 2025. Freelance graphic and UI design since 2024. |
| 🗣️ **Languages** | Somali (native), Arabic (very good), English (professional) |
 
---
 
## 🌱 Beyond the code
 
I enjoy learning how systems work from the foundations: operating systems, networking, databases, security and distributed systems. My goal is simple: become a stronger systems engineer, and keep shipping software that solves real problems.
 
---
 
<div align="center">
 
### 🤝 Let's build the next one
 
<a href="https://soomaalict.kesug.com"><img src="https://img.shields.io/badge/Visit_my_portfolio-14D9D0?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Visit my portfolio"/></a>
<a href="https://wa.me/252612926725"><img src="https://img.shields.io/badge/Chat_on_WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="Chat on WhatsApp"/></a>
<a href="mailto:yare9962@gmail.com"><img src="https://img.shields.io/badge/Send_an_email-8057FF?style=for-the-badge&logo=gmail&logoColor=white" alt="Send an email"/></a>
 
<img src="https://capsule-render.vercel.app/api?type=waving&height=130&section=footer&color=0:FF718D,50:8057FF,100:0E7490&animation=twinkling" width="100%" alt=""/>
 
</div>
 
