<!-- ============================================================
     Portfolio of Eng. Mohamed Dahir Ahmed
     Live: https://soomaalict.kesug.com
     ============================================================ -->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=230&color=0:14D9D0,50:8057FF,100:FF718D&text=Mohamed%20Dahir%20Ahmed&fontSize=52&fontColor=F5F7FF&fontAlignY=36&desc=Full-stack%20software%20engineer%20%E2%80%A2%20Mogadishu&descSize=18&descAlignY=58&animation=fadeIn" alt="Mohamed Dahir Ahmed, full-stack software engineer" width="100%"/>

<a href="https://soomaalict.kesug.com">
  <img src="https://readme-typing-svg.demolab.com?font=Bricolage+Grotesque&weight=600&size=22&pause=1200&color=14D9D0&center=true&vCenter=true&width=720&lines=A+cinematic+portfolio+built+from+scratch;10-scene+particle+film+in+raw+WebGL2;3D+project+corridor+and+skill+planets;Three+files.+No+framework.+No+build+on+the+server." alt="Typing headline"/>
</a>

<br/>

[![Live site](https://img.shields.io/badge/Live-soomaalict.kesug.com-14D9D0?style=for-the-badge&logo=googlechrome&logoColor=white)](https://soomaalict.kesug.com)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-%2B252%20612%20926%20725-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/252612926725)
[![Email](https://img.shields.io/badge/Email-yare9962%40gmail.com-8057FF?style=for-the-badge&logo=gmail&logoColor=white)](mailto:yare9962@gmail.com)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/Vanilla_JS-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![WebGL2](https://img.shields.io/badge/WebGL2-990000?style=flat-square&logo=webgl&logoColor=white)
![SVG](https://img.shields.io/badge/SVG_diagrams-FFB13B?style=flat-square&logo=svg&logoColor=black)
![No framework](https://img.shields.io/badge/framework-none-0B1020?style=flat-square)
![Hosting](https://img.shields.io/badge/hosting-InfinityFree-5B2EFF?style=flat-square)
![Languages](https://img.shields.io/badge/i18n-English%20%7C%20Somali-B18CFF?style=flat-square)

</div>

---

> **The idea:** a portfolio that explains engineering work the way a product film would.
> Thousands of particles form my name, then turn into a globe, a system architecture,
> isolated client databases, an offline sync story and a sign-in flow, all driven by your scroll.
> Everything is hand-written in **one HTML, one CSS and one JavaScript file**.

<div align="center">

| First load | Main content on mobile 4G | Layout shift | Frame rate (desktop, high tier) | Particles |
|:---:|:---:|:---:|:---:|:---:|
| **311 KB** | **1.1 to 1.3 s** | **0.0002** | **59 to 60 fps** | **14,000** |

<sub>Measured with Playwright and Chromium on a laptop on mains power. Mobile figures are simulated, not a real phone.</sub>

</div>

---

## Contents

- [Highlights](#highlights)
- [Architecture](#architecture)
- [The intro film](#the-intro-film)
- [Rendering tiers](#rendering-tiers)
- [Inside one frame](#inside-one-frame)
- [Build and deploy](#build-and-deploy)
- [Project structure](#project-structure)
- [Accessibility and fallbacks](#accessibility-and-fallbacks)
- [Privacy and security](#privacy-and-security)
- [Work shown on the site](#work-shown-on-the-site)
- [About me](#about-me)

---

## Highlights

<table>
<tr>
<td width="50%" valign="top">

### 🎬 Cinematic intro
- One continuous particle system, **14,000 particles** on capable desktops
- **10 scroll-driven scenes**, each with a large animated SVG diagram
- Play, Skip and a clickable chapter rail
- Plays correctly in reverse when you scroll back up

</td>
<td width="50%" valign="top">

### 🧊 3D sections
- **Selected work:** a 3D corridor of projects, one per screen
- **Expertise:** 7 skill planets with skills as orbiting moons
- Mouse, touch, keyboard and swipe on every control
- Pure CSS 3D transforms, so all text stays sharp

</td>
</tr>
<tr>
<td valign="top">

### 🌌 Aurora identity
- Three colour schemes: **Borealis**, **Twilight**, **Glacier**
- Light curtains from two small greyscale images tinted by CSS
- Glass surfaces only where they carry meaning

</td>
<td valign="top">

### ⚙️ Engineering
- No framework, no library, and no server-side build
- Raw **WebGL2** renderer, with a Canvas 2D fallback
- English and Somali, remembered per visitor
- WhatsApp contact with a real, pre-filled `wa.me` link

</td>
</tr>
</table>

---

## Architecture

```mermaid
flowchart LR
    U(["👤 Visitor"]) --> SEC{{"InfinityFree<br/>browser check"}}
    SEC --> HTML["index.html<br/>complete content<br/>works without JS"]
    HTML --> CSS["style.css<br/>tokens, 3 schemes,<br/>layouts, motion"]
    HTML --> JS["script.js"]

    subgraph JSM ["script.js modules"]
        direction TB
        BOOT["Boot<br/>language and scheme<br/>before first paint"]
        I18N["i18n<br/>English / Somali"]
        SIM["Particle simulation<br/>springs, noise, ripple<br/>typed arrays"]
        GL["WebGL2 renderer<br/>gl.POINTS + shader"]
        C2D["Canvas 2D renderer<br/>fallback"]
        SVG["Diagram layer<br/>SVG, scroll-driven"]
        C3D["3D corridor<br/>Selected work"]
        PLN["3D planets<br/>Expertise"]
        FORM["Contact<br/>wa.me + mailto"]
    end

    JS --> BOOT & I18N
    JS --> SIM
    SIM --> GL & C2D
    JS --> SVG & C3D & PLN & FORM
    FORM --> WA(["💬 WhatsApp"])

    classDef node fill:#0B1020,stroke:#14D9D0,color:#F5F7FF
    classDef ext fill:#1a1236,stroke:#B18CFF,color:#F5F7FF
    classDef hot fill:#14313a,stroke:#45C8F5,color:#F5F7FF
    class HTML,CSS,JS,BOOT,I18N,SVG,C3D,PLN,FORM node
    class U,WA,SEC ext
    class SIM,GL,C2D hot
```

---

## The intro film

Ten scenes, one particle system. Each scene **enters**, **builds**, plays its **story**, **holds** still for reading, then **dissolves** into the next.

```mermaid
flowchart LR
    S1["1 · Name<br/>particles assemble"] --> S2["2 · Globe<br/>pin on Mogadishu"]
    S2 --> S3["3 · ROBLE<br/>scan line"]
    S3 --> S4["4 · Architecture<br/>two data lanes"]
    S4 --> S5["5 · Clients apart<br/>one schema each"]
    S5 --> S6["6 · Offline-first<br/>queue, then sync"]
    S6 --> S7["7 · Secure sign-in<br/>password, MFA, device"]
    S7 --> S8["8 · Mobile<br/>real screen, award"]
    S8 --> S9["9 · Journey<br/>2012 to 2025"]
    S9 --> S10["10 · HELLO<br/>WhatsApp, email"]

    classDef s fill:#0B1020,stroke:#8057FF,color:#F5F7FF
    classDef e fill:#14313a,stroke:#14D9D0,color:#F5F7FF
    class S2,S3,S4,S5,S6,S7,S8,S9 s
    class S1,S10 e
```

<details>
<summary><b>What the diagrams show</b></summary>

<br/>

**Scene 4: architecture.** Only what the CV states: two lanes, web and offline sync.

```mermaid
flowchart LR
    subgraph WEB ["Web lane"]
        R["🖥️ Remix web app<br/>strict TypeScript"] <--> P[("🐘 PostgreSQL<br/>Prisma")]
    end
    subgraph OFF ["Offline sync lane"]
        D["📱 Staff devices<br/>RxDB"] <--> G["⚡ Go sync relay<br/>Echo v4 + SQLite"]
    end
    classDef n fill:#0B1020,stroke:#14D9D0,color:#F5F7FF
    class R,P,D,G n
```

**Scene 5: clients kept apart.** A request tagged with a client reaches only that client's schema.

```mermaid
flowchart LR
    REQ(["Request<br/>tagged Client A"]) --> GATE{"Tenant gate"}
    GATE -->|allowed| A[("schema client_a")]
    GATE -. locked .-> B[("schema client_b")]
    GATE -. locked .-> C[("schema client_c")]
    classDef ok fill:#0f2e2b,stroke:#14D9D0,color:#F5F7FF
    classDef no fill:#2a1420,stroke:#FF718D,color:#F5F7FF
    class A ok
    class B,C no
```

**Scene 6: offline-first.**

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Online
    Online --> Offline: connection lost
    Offline --> Offline: changes saved on device
    Offline --> Syncing: connection back
    Syncing --> Online: queue sent, all synced
```

**Scene 7: secure sign-in.**

```mermaid
flowchart LR
    PW["🔑 Password"] --> OTP["🔢 One-time code<br/>MFA"] --> DEV["📱 Trusted device"] --> OK(["✅ Signed in"])
    classDef n fill:#0B1020,stroke:#B18CFF,color:#F5F7FF
    class PW,OTP,DEV,OK n
```

</details>

---

## Rendering tiers

The site chooses a quality tier at start-up and steps down on its own if frames stay slow.

```mermaid
flowchart TD
    START(["Page loads"]) --> RM{"Reduced motion<br/>requested?"}
    RM -->|yes| STILL["Still<br/>no animation, unpinned scenes"]
    RM -->|no| GL2{"WebGL2<br/>available?"}
    GL2 -->|no| LOW["Low<br/>Canvas 2D, fewer particles"]
    GL2 -->|yes| DEV{"Strong desktop?"}
    DEV -->|yes| HIGH["High<br/>WebGL2, 14,000 particles"]
    DEV -->|no| MED["Medium<br/>WebGL2, fewer particles"]
    HIGH --> WATCH{"Slow frames<br/>for 2 seconds?"}
    MED --> WATCH
    WATCH -->|yes| DOWN["Drop one tier"]
    WATCH -->|no| KEEP["Keep tier"]

    classDef t fill:#0B1020,stroke:#14D9D0,color:#F5F7FF
    classDef q fill:#1a1236,stroke:#8057FF,color:#F5F7FF
    class STILL,LOW,HIGH,MED,DOWN,KEEP t
    class RM,GL2,DEV,WATCH q
```

Any tier can be forced for testing with `?tier=high`, `medium`, `low` or `still`.

---

## Inside one frame

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant S as Scroll state
    participant P as Particle sim
    participant R as Renderer
    participant D as SVG diagrams
    B->>S: requestAnimationFrame
    S->>S: smooth the scroll position
    S->>P: scene and progress (0 to 1)
    P->>P: springs, noise, pointer push
    P->>R: one typed-array upload
    R->>B: one draw call
    S-->>D: diagram update (every second frame)
    Note over P,R: Paused when the hero is off screen,<br/>the tab is hidden or a dialog is open
```

---

## Build and deploy

Sources live in `_dev/`. A small generator writes the three site files, so the uploaded site stays tiny and readable.

```mermaid
flowchart LR
    SRC["_dev/src<br/>templates, scenes,<br/>styles, strings"] --> GEN["gen.cjs"]
    GEN --> SITE["site/<br/>index.html · style.css<br/>script.js · .htaccess"]
    IMG["images/<br/>originals"] --> OPT["Optimise<br/>crop, WebP + JPEG,<br/>strip metadata"] --> SITE
    CV["Original CV"] --> RED["cv_make.py<br/>real redaction"] --> SITE
    SITE --> ZIP["zip.py"] --> UP["portfolio-upload.zip"]
    UP --> HOST[("InfinityFree<br/>htdocs")]
    HOST --> LIVE(["🌐 soomaalict.kesug.com"])

    classDef n fill:#0B1020,stroke:#14D9D0,color:#F5F7FF
    classDef k fill:#2a1420,stroke:#FF718D,color:#F5F7FF
    class SRC,GEN,SITE,OPT,RED,ZIP,UP,HOST,LIVE n
    class IMG,CV k
```

**To rebuild after a change:**

```bash
cd _dev
python3 cv_make.py      # public CV with private details removed
node gen.cjs            # writes site/index.html, style.css, script.js
python3 zip.py          # writes portfolio-upload.zip
```

**To publish:** File Manager → `htdocs` → **Upload & Unzip** → `portfolio-upload.zip`. Then check that `index.html` sits directly in `htdocs`.

---

## Project structure

```text
portfolio/
├── site/                     # the website: the only part that is uploaded
│   ├── index.html
│   ├── style.css
│   ├── script.js
│   ├── .htaccess             # caching, compression, security headers
│   └── assets/
│       ├── fonts/            # self-hosted WOFF2 subsets
│       ├── img/              # optimised WebP + JPEG, metadata stripped
│       └── cv/               # public, redacted CV
├── _dev/                     # sources, generator and test scripts
├── review/                   # screenshots of every scene for review
└── strings-en-so.md          # every text in English and Somali
```

---

## Accessibility and fallbacks

| Situation | What happens |
|---|---|
| Keyboard only | Every control works: intro, chapter rail, corridor, planets, dialogs, gallery, menu. Escape closes dialogs and the menu. |
| `prefers-reduced-motion` | No animation. The intro becomes normal sections with finished diagrams. |
| JavaScript off | All text, diagram labels and projects are readable as plain HTML. |
| Weak device | Automatic step down to a lighter renderer. |
| Touch screens | 44 px targets. Swipe for the corridor, planets and gallery. |

Automated accessibility checks pass in all three colour schemes.

---

## Privacy and security

- **CV:** the public CV is produced with real PDF redaction. Date of birth, certificate number and street are removed, not just covered.
- **Images:** every published image has its EXIF, GPS and XMP metadata stripped. Customer data in screenshots is blurred.
- **Code:** no secrets, keys or tokens anywhere in the site.
- **Server:** `.htaccess` sets `nosniff`, a referrer policy, frame protection and a permissions policy.
- **WhatsApp:** the form only opens WhatsApp with a filled-in message. Nothing is sent until the visitor presses Send.

---

## Work shown on the site

| Project | Status | Stack |
|---|---|---|
| **Hospitality Platform:** online and offline, several apps in one monorepo | 🟢 Live in East Africa | Remix, TypeScript, PostgreSQL, Prisma, Go, RxDB |
| **Utility app:** billing for service branches and electricity companies | 🟢 Live | Android, Python, Flask |
| **ROBLE:** business operating system | 🟡 In development | Remix, TypeScript, PostgreSQL, Go, RxDB |
| **Offline Sync Relay** | Part of the platform | Go 1.24, Echo v4, SQLite, RxDB |
| **Secure Authentication** | Part of the platform | Cookie sessions, MFA, trusted devices |
| **Award-winning mobile app**, Best Project, UNISO 2024 | 🏆 Award | Android, MVVM, REST, payment gateway |
| **Diini Library** | 🟡 In development | Flutter, Dart, SQLite |

---

## About me

**Eng. Mohamed Dahir Ahmed**, full-stack software engineer in Mogadishu, Somalia.
Since 2020 I have taken client systems from the first requirement to live operation: design, development, testing, deployment, training and support.

```mermaid
flowchart LR
    Y1["2012 to 2020<br/>Islamic and Arabic<br/>sciences"] --> Y2["2020<br/>First client<br/>projects"]
    Y2 --> Y3["2024<br/>Best Project Award<br/>UNISO"]
    Y3 --> Y4["2025<br/>B.Sc. Computer Science<br/>CGPA 3.41"]
    Y4 --> Y5["Now<br/>Live systems in<br/>East Africa"]
    classDef n fill:#0B1020,stroke:#14D9D0,color:#F5F7FF
    classDef now fill:#14313a,stroke:#FF718D,color:#F5F7FF
    class Y1,Y2,Y3,Y4 n
    class Y5 now
```

<div align="center">

**Stack I work with**

![Remix](https://img.shields.io/badge/Remix-000000?style=for-the-badge&logo=remix&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white)

<br/>

**Let's build the next one.**

[![Visit the portfolio](https://img.shields.io/badge/Visit_the_portfolio-14D9D0?style=for-the-badge&logo=googlechrome&logoColor=white)](https://soomaalict.kesug.com)
[![Chat on WhatsApp](https://img.shields.io/badge/Chat_on_WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/252612926725)
[![Send an email](https://img.shields.io/badge/Send_an_email-8057FF?style=for-the-badge&logo=gmail&logoColor=white)](mailto:yare9962@gmail.com)

<img src="https://capsule-render.vercel.app/api?type=waving&height=120&section=footer&color=0:FF718D,50:8057FF,100:14D9D0" width="100%" alt=""/>

</div>
