# Tafseer Al-Furqan · تفسير الفرقان

**Ad-free Android Quran study platform | Offline-first architecture | Agentic AI interoperability | Multi-agent SDLC**

Designed and developed by [Mohammad Muddasir](https://www.linkedin.com/in/muddasir107/) · Senior Mobile Engineer

Tafseer Al-Furqan combines Quran reading, multilingual translations, Tafseer Ibn Kathir, audio recitations, word-by-word learning and contextual search in an Android application built using Kotlin and Jetpack Compose. The project demonstrates both **AI-enabled application architecture** and **AI-agent-assisted software engineering**, with automated Android build and release workflows.

> **Public portfolio & technical case study** — The underlying application repository is private. This showcase is publicly accessible and presents the product, Android architecture, agentic AI integration, five specialist development-agent roles and automated delivery design without exposing application source code, installable APKs, bundled datasets, recordings or credentials.

| Engineering highlight | Approach |
| --- | --- |
| Mobile system design | Offline-first Android architecture, reactive Compose UI and local data synchronization |
| Agentic AI | Typed Android AppFunctions and a local retrieval, intent-routing and memory workflow |
| AI-assisted engineering | Five defined agent roles across workspace engineering, R&D, Quran verification, Hadith/Seerah and Tawheed |
| Delivery | Automated quality checks, APK/AAB packaging and a conditional Google Play internal-track pipeline |

**Availability:** Engineering showcase only; no public download or production release is claimed.

## Product capabilities

| Area | Experience |
| --- | --- |
| Quran & Tafseer | 114 Surahs, verse-by-verse Arabic reading, English and Urdu translations, Tafseer Ibn Kathir |
| Learning | Word-by-word meanings and Android text-to-speech pronunciation |
| Intelligent discovery | Local verse and theme search, contextual explanations and reading-position recall |
| Personalization | Recent queries, interest-based recommendations and a saved note/excerpt memory space |
| Recitation | Media playback, reciter selection, mini-player, downloadable audio and local playback paths |
| Islamic utilities | Tasbih, Zikr, prayer times and native PDF reading |

**Current core vs. next-generation R&D:** The core Android reader and AI integrations live on the application's main branch. The next-generation feature branch adds Hadith library and Sahaba profiles, Prophetic Seerah timeline, Tawheed reflections, Islamic motivation and children's learning screens, settings, additional Quran typography and evolved audio/cache infrastructure. These changes are being prepared for integration; they are not represented as already released.

## 1. End-to-end application architecture

```mermaid
flowchart TD
    R["Reader"] --> UI["Jetpack Compose · Material 3"]
    UI --> VM["ViewModels · StateFlow"]
    UI --> HELP["Local AI Helper"]
    EA["Compatible Android AI agent"] --> AF["Android AppFunctions"]
    AF --> REPO["Repository layer"]
    VM --> REPO
    HELP --> REPO
    REPO --> DB["Room / SQLite"]
    REPO --> JSON["Bundled and downloaded Quran data"]
    REPO --> MEM["Local preferences, history and memory"]
    REPO --> API["Remote content fallback"]
    VM --> AUDIO["Recitation engine"]
    AUDIO --> CACHE["Downloaded audio / cache"]
    AUDIO --> CDN["Recitation streams"]
    VM --> TTS["Android TextToSpeech"]
    VM --> PDF["Native PDF rendering"]
```

A single Android module is organized into logical presentation, state, repository and platform infrastructure layers. The system follows MVVM, unidirectional data flow, repository-based access and Clean Architecture principles. ViewModels coordinate the reading and media experience; Kotlin coroutines handle asynchronous operations; StateFlow exposes observable screen state. An app-scoped dependency container and ViewModel factory wire the components.

### Technology stack

| Category | Technologies |
| --- | --- |
| Language and UI | Kotlin, Jetpack Compose, Material 3, Navigation Compose |
| Architecture | MVVM, UDF, ViewModel, Flow, StateFlow, Coroutines, repository pattern |
| Persistence | Room, SQLite, local JSON, shared preferences |
| Networking | Retrofit, OkHttp |
| Media | Media3/ExoPlayer, Android TextToSpeech, PdfRenderer; native MediaPlayer and additional caching in R&D |
| Agent integration | AndroidX AppFunctions, typed Kotlin models, KSP |
| Platform | Android API 28+, target API 36, compile SDK 37, Java 17 compatibility |
| Automation | Gradle, GitHub Actions, Android lint, APK/AAB build artifacts, Google Play internal testing configuration |

## 2. Agentic AI at runtime

There are two complementary forms of intelligence: the in-app AI Helper and structured tools for compatible Android system agents.

### A. Local AI Helper: intent, retrieval, context and memory

```mermaid
flowchart TD
    Q["Reader asks a question"] --> N["Normalize query + update local history"]
    N --> I{"Route intent"}
    I -->|Search| K["Lexical search"]
    I -->|Search| T["Thematic search"]
    K --> F["Combine results and deduplicate references"]
    T --> F
    F --> C["Rule-based contextual synthesis"]
    I -->|Resume reading| L["Read saved Surah and Ayah"]
    I -->|Save / recall| M["Local note and excerpt memory"]
    C --> O["Present verses and contextual guidance"]
    L --> O
    M --> O
    N --> P["Interest-based recommendations"]
    P --> O
```

- **Intent routing:** distinguishes verse/theme search, reading-position requests and memory interactions.
- **Retrieval:** searches available verse text, transliteration, translation and Tafseer fields using local database queries or in-memory search; theme matching adds related references.
- **Grounding:** deduplicates matching verses by Surah and Ayah, and pairs references with predefined contextual explanations.
- **Memory:** stores recent searches, interests and explicit saved notes/excerpts locally; recommends relevant reading based on previous topics.
- **Transparency:** the existing AI Helper uses deterministic contextual rules, not an embedded generative LLM. Vector embeddings, on-device model inference and generative RAG remain research directions.

### B. Android system-agent tool integration

[Android AppFunctions](https://developer.android.com/ai/appfunctions) enables compatible Android clients to discover and invoke structured application capabilities. The app exposes a typed service rather than asking an external assistant to manipulate the UI.

```mermaid
sequenceDiagram
    actor Reader
    participant Agent as Compatible Android agent
    participant AF as Android AppFunctions
    participant Repo as Quran repository
    participant Store as Local dataset
    Reader->>Agent: Where is mercy mentioned?
    Agent->>AF: searchAyahs(query)
    AF->>Repo: Retrieve matching verses
    Repo->>Store: Query local text
    Store-->>Repo: Source verse records
    Repo-->>AF: Structured results
    AF-->>Agent: Matching Arabic text and translation
    Agent-->>Reader: Present retrieved references
```

| Reader request | Tool | Structured output |
| --- | --- | --- |
| Find Al-Fatihah | `searchQuran` | Chapter details from the app dataset |
| Find verses mentioning mercy | `searchAyahs` | Verse references, Arabic text, English translation and transliteration |
| Where did I stop reading? | `getLastRead` | Saved Surah and Ayah |

The service uses annotated Kotlin function declarations and serializable result models, KSP-generated metadata, background I/O and scoped platform binding. System-agent access depends on an Android 16+ device, compatible calling client and permissions. Search does not invent Quranic text or independently write religious interpretations.

## 3. Multi-agent software development lifecycle

The development architecture maintains a documented multi-agent role system with research, specialist domain work, engineering integration and verification.

| Agent role | Responsibility |
| --- | --- |
| Workspace Engineering Agent | Plans Android changes, implements Kotlin/Compose features, refactors, integrates and checks work |
| R&D Agent | Researches emerging Android and AI capabilities, evaluates feasibility, drafts technical proposals and defines domain-specialist roles |
| Hadith & Seerah Agent | Designs Hadith ingestion/search, Seerah timeline and narrator-profile features |
| Quran Verification Agent | Validates Quranic text, diacritics, font rendering, translations, word-by-word mapping, audio and retrieval behavior |
| Tawheed Agent | Researches and categorizes Quran/Hadith references and reflection-oriented presentation |

The last two specialized role definitions are in the next-generation R&D branch, pending merge.

### Agentic automation and feedback loop

```mermaid
flowchart TD
    U["Developer request / research backlog"] --> RD["R&D agent: analyze and propose"]
    RD --> APPROVE{"Developer approval"}
    APPROVE -->|Revise| RD
    APPROVE -->|Approve| ENG["Workspace agent: plan and coordinate"]
    ENG --> ROUTE{"Domain selection"}
    ROUTE -->|Quran| QA["Quran verification agent"]
    ROUTE -->|Hadith and Seerah| HA["Hadith and Seerah agent"]
    ROUTE -->|Tawheed| TA["Tawheed agent"]
    ROUTE -->|General Android| WA["Workspace engineering agent"]
    QA --> MERGE["Implementation and integration"]
    HA --> MERGE
    TA --> MERGE
    WA --> MERGE
    MERGE --> CHECK["Code review, lint, tests and content validation"]
    CHECK -->|Issues| ENG
    CHECK -->|Ready| PR["Feature branch / PR"]
    PR --> CI["GitHub Actions quality gate"]
    CI -->|Fail| ENG
    CI -->|Pass + review| MAIN["Main branch"]
    MAIN --> RELEASE["Internal release preparation"]
```

The shared agent context includes product specification, technical stack, code standards, design guidelines, R&D backlog and implementation status. This supports repeatable research → design → approval → specialist execution → integration → verification → documentation and handoff.

The agent role files describe an AI-assisted engineering protocol, with the developer approving implementation and merge decisions. They are not a deployed always-on multi-agent scheduler. CI/CD is the automatically executed part of the delivery pipeline.

## 4. Offline-first data and media automation

```mermaid
flowchart TD
    S["App initialization"] --> C{"Synchronized local database available?"}
    C -->|Yes| R["Read existing Room records"]
    C -->|No| J["Load bundled or downloaded Quran dataset"]
    J --> SYNC["Parse records and synchronize Room"]
    SYNC --> R
    J --> UI["Reader experience"]
    R --> UI
    S --> BG["Background download queue"]
    BG --> T["Tafseer dataset preparation"]
    T --> A["Priority recitation downloads"]
    A --> L["App-local storage"]
    L --> UI
```

Tafseer lookup prioritizes local cached content and SQLite data, with a remote fallback when needed. Recitations can use downloaded files or online streams. Word-by-word data can be prepared on demand, and the native PDF engine renders study documents. Supplementary material may require an initial network download; offline access depends on the data available on the device.

## 5. CI/CD and Google Play delivery

The application repository contains an automated GitHub Actions workflow for main pushes, pull requests, version tags and manual runs.

```mermaid
flowchart LR
    A["Push / PR / release trigger"] --> B["JDK 17 + Gradle"]
    B --> C["Unit test + Android lint"]
    C -->|Pass| D["Debug APK + release AAB"]
    C -->|Fail| F["Fix and re-run"]
    D --> E["Upload artifacts"]
    E --> G{"Tag / manual release?"}
    G -->|No| H["CI complete"]
    G -->|Yes| I["Signed AAB"]
    I --> J["Google Play internal track"]
    J --> K["Internal testing"]
```

| Stage | Automation |
| --- | --- |
| Continuous integration | Checkout, environment configuration, Gradle caching |
| Quality gate | Unit-test and lint tasks before artifact packaging |
| Packaging | Debug APK and release Android App Bundle |
| Delivery | Conditional signed bundle and Google Play internal-track upload |
| Release health | Successful checks, valid artifacts, signing and confirmed internal delivery; failures stop promotion |

The delivery flow is configured; a green build or successful Play deployment requires verification of a specific run. Internal-track delivery is not equivalent to a public production release.

## 6. Next-generation roadmap

| Initiative | Status |
| --- | --- |
| Hadith, Sahaba and Seerah experiences | Feature-branch implementation, pending integration and content verification |
| Tawheed and reflection learning | Feature-branch implementation |
| Motivation, children's education, typography and settings | Feature-branch implementation |
| Recitation/audio improvements and media cache | Feature-branch implementation; regression verification needed |
| On-device semantic search, model-assisted Tafseer study and learning personalization | Research, not a currently integrated generative model |
| Expanded regression, instrumentation and religious content checks | Ongoing engineering work |

The project is designed to preserve authentic text, distinguish source material from contextual guidance, and keep ads out of the reading experience. AI-assisted content and software changes require source review, especially for Quran and Hadith material.

## Feedback and project access

This repository is a public, documentation-only showcase. The underlying application source and religious datasets are maintained separately.

For feedback, [open an issue](https://github.com/MuddasirT/Tafseer-Al-Furqan-Showcase/issues). For a text correction, include the source reference (Surah/Ayah or Hadith), language, displayed wording and trusted reference.

**Mohammad Muddasir** · [GitHub](https://github.com/MuddasirT) · [LinkedIn](https://www.linkedin.com/in/muddasir107/)
