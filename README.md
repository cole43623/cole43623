<div align="center">

<img src="assets/banner.svg" alt="Simone Marinelli. Independent software engineer, computational mathematics." width="100%">

</div>

I build full-stack web systems designed to run at **zero recurring cost**, and I investigate discrete mathematical problems where computation meets structure.

The common thread in my work isn't a framework, it's working from first principles: removing paid infrastructure from web architecture, reverse-engineering brittle DOM interfaces with small userscripts, and searching finite groups for structures nobody has mapped yet.

<p>
  <a href="https://github.com/cole43623"><img src="https://img.shields.io/badge/GitHub-cole43623-181717?style=for-the-badge&logo=github" alt="GitHub"></a>
  <a href="https://oeis.org/A398318"><img src="https://img.shields.io/badge/OEIS-3%20sequences-F2C500?style=for-the-badge&logoColor=black" alt="OEIS, 3 sequences"></a>
  <a href="https://sala-seven.vercel.app/"><img src="https://img.shields.io/badge/SALA-live-0F2A4A?style=for-the-badge&logo=vercel" alt="SALA, live"></a>
</p>

---

## Index

| ID | Work | Domain | State | Link |
| :-- | :-- | :-- | :-- | :-- |
| 01 | **OEIS A398318 · A398895 · A398896** | Rubik's Cube group · max-order words | Published | [oeis.org/A398318](https://oeis.org/A398318) |
| 02 | **SALA** | Film & TV tracking platform | Active | [sala-seven.vercel.app](https://sala-seven.vercel.app/) |
| 03 | **Parle** (`wordle2`) | Daily word game · localization | Deployed | n/a |
| 04 | **ft_transcendence** | Real-time multiplayer trivia | Completed | n/a |
| 05 | **Mr. 100 Tiramisù** | Multilingual booking prototype | Prototype | [tiramisu-cyan.vercel.app](https://tiramisu-cyan.vercel.app/) |
| 06 | **Browser Userscripts** | Tampermonkey DOM tooling | Utility | n/a |

---

## 01 · Mathematical Research

### OEIS: Rubik's Cube group

**Published July–August 2026 · On-Line Encyclopedia of Integer Sequences**

Three original integer sequences counting the words of length n, over three different move sets of the Rubik's Cube, whose product in the Rubik's Cube group has the maximum order among all words of that length:

| Sequence | Move set | Link |
| :-- | :-- | :-- |
| A398318 | 6 one-directional face turns {U,D,L,R,F,B}, no inverses, no double turns | [oeis.org/A398318](https://oeis.org/A398318) |
| A398895 | 12 Quarter Turn Metric (QTM) generators, i.e. face turns and their inverses | [oeis.org/A398895](https://oeis.org/A398895) |
| A398896 | 18 Half Turn Metric (HTM/FTM) generators, i.e. QTM plus double turns | [oeis.org/A398896](https://oeis.org/A398896) |

<div align="center">

<img src="assets/a398318-chart.svg" alt="Bar chart of the first 13 terms of OEIS A398318 on a log scale, growing from 6 to 73,339,344." width="100%">

</div>

It started as practical familiarity with the puzzle (CFOP speedsolving) and grew into a computational study of its group structure: translating physical move sequences into algebraic objects, computing element orders systematically, and submitting verified results, together with the C program used to compute them, to the permanent mathematical literature.

---

## 02 · Flagship Engineering

### [SALA](https://sala-seven.vercel.app/)

**Active development · Film & television tracking platform**

A full-stack cinema and series tracker built as a self-contained, zero-cost production architecture, with no paid SaaS tiers.

- **External data orchestration:** unifies metadata, cataloging and discovery from the **TVDB** and **Trakt** APIs in a single responsive interface, with seasonal and ranked lists.
- **On-demand translation:** user comments are translated in-app, so discussions about international films and series stay readable across languages.
- **Zero-cost hosting and mail:** runs on **Next.js** (Vercel) and **Supabase**, with custom-domain email routing built from **Brevo** and **ImprovMX**.

| Layer | Stack |
| :-- | :-- |
| Client / SSR | Next.js · React · TypeScript · Tailwind CSS |
| Data & Auth | Supabase (PostgreSQL) |
| Integrations | TVDB API · Trakt API · on-demand translation |
| Delivery | Vercel · Brevo · ImprovMX |

---

## 03 · Selected Systems & Prototypes

### Parle (`wordle2`)
Daily word game with localization support. *Deployed.*

### ft_transcendence
Real-time multiplayer trivia built on **WebSockets** as part of the 42 curriculum. *Completed.*

### [Mr. 100 Tiramisù](https://tiramisu-cyan.vercel.app/)
Multilingual booking prototype, deployed on Vercel. *Prototype.*

### Browser Userscripts
Small **Tampermonkey** scripts that reverse brittle DOM interfaces and patch them into something usable. *Utility.*

---

## 04 · Open Inquiries

Active research threads and experiments. Not shipped yet, documented here as ongoing work.

- **Compact language models:** exploring **Python** and **PyTorch** training pipelines for ~1B-parameter models (e.g. Qwen 1B).

---

## 05 · Working Stack

**Core**
<p>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
</p>

**Web**
<p>
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js">
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/Tailwind%20CSS-0F172A?style=for-the-badge&logo=tailwindcss&logoColor=38BDF8" alt="Tailwind CSS">
</p>

**Backend**
<p>
  <img src="https://img.shields.io/badge/Supabase-1C1C1C?style=for-the-badge&logo=supabase&logoColor=3ECF8E" alt="Supabase">
  <img src="https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white" alt="Prisma">
  <img src="https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white" alt="Django">
  <img src="https://img.shields.io/badge/WebSockets-010101?style=for-the-badge&logo=socketdotio&logoColor=white" alt="WebSockets">
</p>

**Infra**
<p>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel">
  <img src="https://img.shields.io/badge/Cloudflare%20Pages-F38020?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Cloudflare Pages">
  <img src="https://img.shields.io/badge/Brevo-0B996E?style=for-the-badge&logo=brevo&logoColor=white" alt="Brevo">
  <img src="https://img.shields.io/badge/ImprovMX-2563EB?style=for-the-badge&logo=maildotru&logoColor=white" alt="ImprovMX">
</p>

**Environment**
<p>
  <img src="https://img.shields.io/badge/Windows-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Windows">
  <img src="https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white" alt="PowerShell">
  <img src="https://img.shields.io/badge/WSL-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="WSL">
</p>

**Research**
<p>
  <img src="https://img.shields.io/badge/Computational%20group%20theory-DD1100?style=for-the-badge&logo=wolframmathematica&logoColor=white" alt="Computational group theory">
  <img src="https://img.shields.io/badge/PyTorch%20(exploratory)-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch (exploratory)">
</p>

---

## GitHub Activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=cole43623&show_icons=true&hide_border=true&theme=dark&bg_color=0F2A4A&title_color=F2C500&icon_color=F2C500&text_color=F5F7FA">
    <img alt="GitHub stats for cole43623" src="https://github-readme-stats.vercel.app/api?username=cole43623&show_icons=true&hide_border=true&bg_color=0F2A4A&title_color=F2C500&icon_color=F2C500&text_color=F5F7FA" height="170">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=cole43623&layout=compact&hide_border=true&theme=dark&bg_color=0F2A4A&title_color=F2C500&text_color=F5F7FA">
    <img alt="Most used languages of cole43623" src="https://github-readme-stats.vercel.app/api/top-langs/?username=cole43623&layout=compact&hide_border=true&bg_color=0F2A4A&title_color=F2C500&text_color=F5F7FA" height="170">
  </picture>
</p>

---

## Background

- **42 Roma Luiss:** Software Engineering curriculum (2024–2026)
- **Computer science teaching:** taught programming in schools (2024–2025)
- **Statistics:** two years of undergraduate study at Università La Sapienza (probability, inference, linear models)