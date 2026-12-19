<div align="center">
 
<img src="https://capsule-render.vercel.app/api?type=waving&height=240&color=0:14D9D0,50:8057FF,100:FF718D&text=Eng.%20Mohamed%20Dahir%20Ahmed&fontSize=50&fontColor=F5F7FF&fontAlignY=36&desc=Full-stack%20software%20engineer%20%E2%80%A2%20Mogadishu%2C%20Somalia&descSize=18&descAlignY=58&animation=fadeIn" alt="Eng. Mohamed Dahir Ahmed, full-stack software engineer, Mogadishu" width="100%"/>
 
<a href="https://soomaalict.kesug.com">
  <img src="https://readme-typing-svg.demolab.com?font=Bricolage+Grotesque&weight=600&size=22&pause=1300&color=14D9D0&center=true&vCenter=true&width=760&lines=I+build+business+software%2C+from+the+database+to+the+mobile+app.;Live+systems+in+East+Africa%3A+hospitality+and+utilities.;Offline-first.+Multi-tenant.+Secure+by+design.;Remix+%E2%80%A2+TypeScript+%E2%80%A2+Go+%E2%80%A2+PostgreSQL+%E2%80%A2+RxDB" alt="Typing introduction"/>
</a>
 
<br/><br/>
 
[![Portfolio](https://img.shields.io/badge/Portfolio-soomaalict.kesug.com-14D9D0?style=for-the-badge&logo=googlechrome&logoColor=white)](https://soomaalict.kesug.com)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-Chat-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/252612926725)
[![Email](https://img.shields.io/badge/Email-yare9962%40gmail.com-8057FF?style=for-the-badge&logo=gmail&logoColor=white)](mailto:yare9962@gmail.com)
![Location](https://img.shields.io/badge/Mogadishu-Somalia-FF718D?style=for-the-badge&logo=googlemaps&logoColor=white)
 
</div>
 
---
 
## 👋 About me
 
I'm a **full-stack software engineer** in Mogadishu. Since **2020** I have taken client systems from the first requirement to live operation: design, development, testing, deployment, training and support.
 
Today I build **multi-tenant SaaS platforms** with Remix, strict TypeScript and PostgreSQL, plus an **offline-first sync layer** in Go and RxDB, so staff keep working when the internet goes down.
 
<table>
<tr>
<td valign="top" width="50%">
 
**🟢 Live now**
- A hospitality platform in **East Africa**, used by many companies
- A utility billing app used by service branches and **electricity companies**
 
</td>
<td valign="top" width="50%">
 
**🛠️ Building**
- **ROBLE**, a business operating system
- **Diini**, Arabic books with spoken Somali explanations
 
</td>
</tr>
</table>
 
---
 
## 🚀 What I build
 
| Project | Status | What it is | Stack |
|---|:---:|---|---|
| **Hospitality Platform** | 🟢 Live | Online and offline, several apps in one monorepo. Rooms, guests, staff and plans for many properties. | Remix · TypeScript · PostgreSQL · Prisma · Go · RxDB |
| **Utility App** | 🟢 Live | Billing and meter reading for service branches and electricity companies | Android · Python · Flask |
| **ROBLE** | 🟡 In development | Business operating system for companies that sell products | Remix · TypeScript · PostgreSQL · Go · RxDB |
| **Offline Sync Relay** | ⚙️ Core service | Staff keep working without internet. Data syncs when the connection returns. | Go 1.24 · Echo v4 · SQLite · RxDB |
| **Secure Authentication** | ⚙️ Core module | One sign-in shared by every product: cookie sessions, MFA, trusted devices | TypeScript · Radix UI |
| **Award-winning mobile app** | 🏆 UNISO 2024 | Best Project in Mobile Application | Android · MVVM · REST · Payment gateway |
| **Diini Library** | 🟡 In development | Text that highlights in step with the audio | Flutter · Dart · SQLite |
 
---
 
## 🧭 How my platforms are built
 
```mermaid
flowchart LR
    subgraph WEB ["🌐 Web lane"]
        R["Remix web app<br/>strict TypeScript"] <--> P[("PostgreSQL<br/>Prisma")]
    end
    subgraph OFF ["📴 Offline sync lane"]
        D["Staff devices<br/>RxDB"] <--> G["Go sync relay<br/>Echo v4 + SQLite"]
    end
    A["🔐 Shared sign-in<br/>MFA + trusted devices"] -.-> R
    A -.-> D
    classDef n fill:#0B1020,stroke:#14D9D0,color:#F5F7FF
    classDef s fill:#1a1236,stroke:#B18CFF,color:#F5F7FF
    class R,P,D,G n
    class A s
```
 
<table>
<tr>
<td width="50%" valign="top">
 
**Each client keeps its own schema**
 
```mermaid
flowchart TD
    Q(["Request<br/>Client A"]) --> T{"Tenant gate"}
    T -->|allowed| SA[("client_a")]
    T -. locked .-> SB[("client_b")]
    T -. locked .-> SC[("client_c")]
    classDef ok fill:#0f2e2b,stroke:#14D9D0,color:#F5F7FF
    classDef no fill:#2a1420,stroke:#FF718D,color:#F5F7FF
    class SA ok
    class SB,SC no
```
 
</td>
<td width="50%" valign="top">
 
**Work continues offline**
 
```mermaid
stateDiagram-v2
    [*] --> Online
    Online --> Offline: connection lost
    Offline --> Offline: saved on device
    Offline --> Syncing: back online
    Syncing --> Online: all synced
```
 
</td>
</tr>
</table>
 
---
 
## 🧰 Tech stack
 
<div align="center">
 
**Full-stack web**<br/>
![Remix](https://img.shields.io/badge/Remix-000000?style=flat-square&logo=remix&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Radix UI](https://img.shields.io/badge/Radix_UI-161618?style=flat-square&logo=radixui&logoColor=white)
![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-000000?style=flat-square&logo=shadcnui&logoColor=white)
 
**Backend and sync**<br/>
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Echo](https://img.shields.io/badge/Echo_v4-00ADD8?style=flat-square)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![PM2](https://img.shields.io/badge/PM2-2B037A?style=flat-square&logo=pm2&logoColor=white)
 
**Data**<br/>
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![RxDB](https://img.shields.io/badge/RxDB-8D1F89?style=flat-square)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
 
**Mobile**<br/>
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![iOS](https://img.shields.io/badge/iOS-000000?style=flat-square&logo=apple&logoColor=white)
 
**Tools and design**<br/>
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![pnpm](https://img.shields.io/badge/pnpm_monorepo-F69220?style=flat-square&logo=pnpm&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=flat-square&logo=figma&logoColor=white)
![Photoshop](https://img.shields.io/badge/Photoshop-31A8FF?style=flat-square&logo=adobephotoshop&logoColor=white)
 
</div>
 
---
 
## 🛤️ My journey
 
```mermaid
flowchart LR
    A["2012 to 2020<br/>Islamic and Arabic<br/>sciences"] --> B["2020<br/>First client<br/>projects"]
    B --> C["2024<br/>🏆 Best Project<br/>UNISO"]
    C --> D["2025<br/>B.Sc. Computer Science<br/>CGPA 3.41"]
    D --> E["Now<br/>Live systems in<br/>East Africa"]
    classDef n fill:#0B1020,stroke:#14D9D0,color:#F5F7FF
    classDef now fill:#14313a,stroke:#FF718D,color:#F5F7FF
    class A,B,C,D n
    class E now
```
 
| | |
|---|---|
| 🎓 **Education** | B.Sc. Computer Science, University of Somalia (2021 to 2025), CGPA 3.41 / 4.00, Grade A |
| 🏆 **Award** | Best Project, Mobile Application. Faculty of Engineering and Computer Science, UNISO, July 2024 |
| 💼 **Experience** | Full-stack software engineer since 2020. Full-stack developer internship at Taskplete ICT, 2025 |
| 🗣️ **Languages** | Somali (native), Arabic (very good), English (professional) |
 
---
 
<div align="center">
 
### 🤝 Let's build the next one
 
[![Visit my portfolio](https://img.shields.io/badge/Visit_my_portfolio-14D9D0?style=for-the-badge&logo=googlechrome&logoColor=white)](https://soomaalict.kesug.com)
[![Chat on WhatsApp](https://img.shields.io/badge/Chat_on_WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/252612926725)
[![Send an email](https://img.shields.io/badge/Send_an_email-8057FF?style=for-the-badge&logo=gmail&logoColor=white)](mailto:yare9962@gmail.com)
 
<img src="https://capsule-render.vercel.app/api?type=waving&height=120&section=footer&color=0:FF718D,50:8057FF,100:14D9D0" width="100%" alt=""/>
 
</div>
 
