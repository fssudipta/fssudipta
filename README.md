<!--
  PROFILE README: fssudipta
  Editing help: see EDITING_GUIDE.md. Each section starts with a comment like
  ✎ EDIT: …  that marks the text that is safe to change.
-->

<!-- ✎ EDIT: banner. Two versions, one per GitHub theme. Replace both files in assets/ to change it. -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Fatima Sad Sudipta: Computer Science and Engineering, BUET">
</picture>

<!-- ✎ EDIT: links (top). Keep in sync with the Contact section at the bottom. -->
<p align="center">
  <a href="https://www.linkedin.com/in/fs-sudipta/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:fatimasadsudipta@gmail.com">Email</a> &nbsp;·&nbsp;
  <a href="https://codeforces.com/profile/fss_paradox">Codeforces</a> &nbsp;·&nbsp;
  <a href="https://leetcode.com/u/fss_paradox/">LeetCode</a>
</p>

## About

<!-- ✎ EDIT: introduction. Two or three sentences. -->
I'm a Computer Science and Engineering undergraduate at **Bangladesh University of Engineering and Technology (BUET)**, Dhaka (2023 – present). My work so far spans full-stack product development, compilers and operating systems, classical AI, and LLM-based agents, and I'm building experience in cybersecurity and data science through CTFs and datathons.

<!-- ✎ EDIT: current activities. One line each; mark anything unfinished as "ongoing". -->
**Currently**
- Building **[KEEPR](#keepr)**, a social reading and personal-library platform (in active development)
- Competing in **RUET Datathon 2026** (preliminary stage, ongoing)
- Executive Member, Media & Publication, **BUET Cybersecurity Club**

## Featured Projects

<!-- ✎ EDIT: featured projects. Copy one block to add a project; see EDITING_GUIDE.md §3. -->

<a name="keepr"></a>
### KEEPR: Social Reading Platform
`Next.js` `React` `TypeScript` `Supabase` `PostgreSQL` `Tailwind CSS` &nbsp;·&nbsp; *Independent project · in active development · source private*

<img src="assets/plate-keepr.svg" width="100%" alt="Diagram: a KEEPR reading session stored as timed segments, with pauses between them">

A reading tracker combined with a small social network for readers: reading-session tracking, personal libraries, book discovery, statistics, streaks and gamification, and reading communities.

- **Session tracking:** reading sessions are stored as immutable, server-timestamped segments, so elapsed time stays correct across refreshes, offline periods and device changes.
- **Access control:** per-item visibility, blocking, and spoiler gating in book clubs are enforced with PostgreSQL **Row Level Security**, not only in the UI.
- **Habit & gamification:** time-zone-aware goals and streaks, streak freezes, a server-side XP ledger, levels and achievements.
- **Social features:** reading circles with shared weekly goals, clubs with threaded discussion, a chronological feed, challenges, and saved quotes and notes.
- **Testing:** unit tests (Vitest), end-to-end tests (Playwright) and SQL test suites. Installable as a PWA.
- **Not yet implemented:** UI translations, realtime updates, native mobile apps, third-party reading-data imports.
<!-- ✎ EDIT: once you've confirmed the live site, add:  **Live:** https://www.keeprdot.com -->

### SARgonauts: NASA Space Apps Challenge 2025
`Python` `LangGraph` `Gemini API` `OpenRouter` `SQLite` &nbsp;·&nbsp; *Team Leader · hackathon prototype* &nbsp;·&nbsp; [**dheu-agent**](https://github.com/fssudipta/dheu-agent)

<img src="assets/plate-sargonauts.svg" width="100%" alt="Diagram: SARgonauts agents, from marine data through post generation, publishing and logging, plus a letter generator">

LLM agents that turn marine-health data into public communication:

- A **LangGraph** state machine that generates a post with Gemini, publishes it through the X/Twitter API (Tweepy), and logs it to SQLite.
- A weekly agent that summarises the logged posts.
- An advocacy-letter generator (OpenRouter) that writes for three audiences and falls back to a template if the API call fails. It currently runs on simulated data.

### C-Subset Compiler (CSE 310)
`C++17` `ANTLR4` `Flex` `x86 Assembly` &nbsp;·&nbsp; *Course project* &nbsp;·&nbsp; [**3-1/310_compiler**](https://github.com/fssudipta/3-1/tree/main/310_compiler)

<img src="assets/plate-compiler.svg" width="100%" alt="Diagram: compiler pipeline from source through lexer, parser, semantic analysis and code generation to optimised assembly">

A compiler for a subset of C, built in stages:

- lexical analysis (Flex, later ANTLR4) and parsing
- semantic analysis with a scoped symbol table
- code generation to 32-bit x86 assembly
- a **peephole optimiser**.

The build script assembles and runs both the unoptimised and the optimised output, to check that they behave the same.

### Other Projects

| Project | Description | Tech |
|---|---|---|
| [**xv6 Kernel Extensions**](https://github.com/fssudipta/3-1/tree/main/314_OS) | Ten new system calls in xv6-riscv (call history, tracing, an audit trail, per-process call limits, and more); a lottery + two-level MLFQ scheduler; a pthreads synchronisation simulation | C, RISC-V, C++, Bash |
| [**AI Search & Optimisation**](https://github.com/fssudipta/3-1/tree/main/318_AI) | A\* for the n-puzzle (five heuristics); Mancala with minimax, alpha-beta pruning and iterative deepening; TSP with simulated annealing and 2-opt on TSPLIB instances; GRASP for Max-Cut. Each comes with experimental comparisons | Python, NumPy, matplotlib |
| [**IPL Database System**](https://github.com/fssudipta/IPL-Database-System) | Client–server club-management application with a multithreaded socket server and a JavaFX GUI (L1-T2 term project) | Java, JavaFX |
| [**Mini-Hogwarts**](https://github.com/fssudipta/Mini-Hogwarts) | Three graphical mini-games: tic-tac-toe, trivia with scoring, and a rock-paper-scissors variant (L1-T1 term project) | C/C++, OpenGL (iGraphics) |
| [**Design Patterns & Load Testing**](https://github.com/fssudipta/2-2/tree/main/214%20swe) | Creational, structural and behavioural patterns in Java; an Apache JMeter performance test plan | Java, JMeter |

## Technical Skills

<!-- ✎ EDIT: skills. Only list a tool if one of your repos (or KEEPR) uses it. -->
| Area | Technologies |
|---|---|
| **Languages** | C, C++, Java, Python, TypeScript, JavaScript, SQL, PL/SQL, Bash, x86/8086 Assembly, LaTeX |
| **Web & Backend** | Next.js, React, Tailwind CSS, Supabase, PostgreSQL, HTML/CSS |
| **AI / ML & Data** | LangGraph, LangChain, Gemini API, OpenRouter, NumPy, matplotlib, Jupyter |
| **Systems** | xv6-riscv, pthreads, Flex, ANTLR4 |
| **Testing & Tools** | Vitest, Playwright, Apache JMeter, Git, SQLite, JavaFX |

**Interests:** software engineering · systems · AI/ML · natural language processing · cybersecurity · data science · research

## Competitions & Achievements

<!-- ✎ EDIT: competitions. Keep the status honest: Participant / Semifinalist / Finalist / ongoing. -->
| Year | Event | Result |
|---|---|---|
| 2026 | BUET Innovista | **Finalist** |
| 2026 | RUET Datathon | Participant (preliminary stage, ongoing) |
| 2025 | NASA Space Apps Challenge | **Team Leader**, SARgonauts |
| 2025 | BUET Hult Prize | **Semifinalist** |
| 2024 | BUET Hult Prize | **Semifinalist** |
| — | CTF competition <!-- ✎ EDIT: add the event name and year --> | **Global top 50** (team) |
| — | Multiple CTF competitions | Participant |
| — | IUT Datathon <!-- ✎ EDIT: add the year --> | Participant |

## Education

<!-- ✎ EDIT: education -->
| Degree | Institution | Years |
|---|---|---|
| **B.Sc. in Computer Science and Engineering** | Bangladesh University of Engineering and Technology (BUET), Dhaka | 2023 – present |
| Higher Secondary Certificate (General Scholarship) | Viqarunnisa Noon School & College, Dhaka | 2020 – 2022 |
| Secondary School Certificate | Viqarunnisa Noon School & College, Dhaka | 2010 – 2020 |

## Experience

<!-- ✎ EDIT: experience -->
- **Problem Solver & Script Checker**, Udvash Academic & Admission Care · 2023 – present
- **Contributor**, TBS Graduates · Apr 2026 – present
- **Tutor**, self-employed

## Leadership & Activities

<!-- ✎ EDIT: achievements & roles -->
- Executive Member, Media & Publication, **BUET Cybersecurity Club**
- Coordinator, **BUET Brainiacs**
- Volunteer, Inter-University Programming Contest, **BUET CSE Fest 2024**
- Former Active Member, VNSC English Language Club and VNSC Debating Club

## Repositories

<!-- ✎ EDIT: repository index. Full annotated version lives in REPOSITORIES.md. -->
<details>
<summary>All public repositories (10)</summary>
<br>

| Repository | Category | Description |
|---|---|---|
| [dheu-agent](https://github.com/fssudipta/dheu-agent) | AI / Agents | SARgonauts LLM agents, NASA Space Apps 2025 |
| [3-1](https://github.com/fssudipta/3-1) | Coursework (L3-T1) | Compiler, xv6, AI search, 8086 assembly |
| [2-2](https://github.com/fssudipta/2-2) | Coursework (L2-T2) | Design patterns, JMeter, signal processing (NumPy), R-Tree presentation |
| [2-1_Offline-Online](https://github.com/fssudipta/2-1_Offline-Online) | Coursework (L2-T1) | Graph algorithms, red–black tree, binomial heap, PL/SQL |
| [OFFLINES-ONLINES](https://github.com/fssudipta/OFFLINES-ONLINES) | Coursework (L1-T2) | Data structures, OOP in C++ and Java |
| [IPL-Database-System](https://github.com/fssudipta/IPL-Database-System) | Term project | Client–server JavaFX application |
| [Mini-Hogwarts](https://github.com/fssudipta/Mini-Hogwarts) | Term project | Graphical mini-games in C/iGraphics |
| [web-development-project](https://github.com/fssudipta/web-development-project) | Web | Static website (HTML, CSS, JavaScript) |
| [java](https://github.com/fssudipta/java) | Practice | Java OOP exercises |
| [solutions](https://github.com/fssudipta/solutions) | Practice | C programming exercises |

Annotated version: [REPOSITORIES.md](REPOSITORIES.md)

</details>

## Beyond Code

<!-- ✎ EDIT: personal note. One or two sentences. -->
Outside computer science, I enjoy literature, philosophical and creative writing, Greek mythology, and debate.

## Contact

<!-- ✎ EDIT: links. Replace a URL; delete a line to hide it. -->
- **Email:** [fatimasadsudipta@gmail.com](mailto:fatimasadsudipta@gmail.com)
- **LinkedIn:** [linkedin.com/in/fs-sudipta](https://www.linkedin.com/in/fs-sudipta/)
- **Codeforces:** [fss_paradox](https://codeforces.com/profile/fss_paradox)
- **LeetCode:** [fss_paradox](https://leetcode.com/u/fss_paradox/)
<!-- ✎ EDIT: optional, uncomment and fill in when available:
- **CTFtime:** [team name](CTFTIME_URL)
- **Kaggle:** [username](KAGGLE_URL)
-->
