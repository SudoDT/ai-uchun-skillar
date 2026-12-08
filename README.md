<div align="center">

<img src="https://img.shields.io/badge/AI-SKILLS-6C2BD9?style=for-the-badge&logo=openai&logoColor=white" alt="AI Skills" height="42" />

# 🧠 AI UCHUN SKILLAR TO'PLAMI

### The Ultimate Multi-Language Agent Skills Collection

[![Skills](https://img.shields.io/badge/Skills-120%2B-4B32C3?style=flat-square)](./)
[![Categories](https://img.shields.io/badge/Categories-19-00A6ED?style=flat-square)](./)
[![Files](https://img.shields.io/badge/Files-29%2C910-2EA043?style=flat-square)](./)
[![Size](https://img.shields.io/badge/Size-~340%20MB-F5A623?style=flat-square)](./)
[![i18n](https://img.shields.io/badge/i18n-UZ%20%7C%20EN%20%7C%20RU%20%7C%20TR-7B61FF?style=flat-square)](./)
[![Status](https://img.shields.io/badge/Status-Read--Only-red?style=flat-square)](./CONTRIBUTING.md)
[![License](https://img.shields.io/badge/License-MIT%20%2B%20Upstream-important?style=flat-square)](./LICENSE)
[![Commits](https://img.shields.io/badge/Commits-20-blue?style=flat-square)](./)

**🇺🇿 O'zbekcha** · **🇬🇧 English** · **🇷🇺 Русский** · **🇹🇷 Türkçe**

</div>

---

## ⚡ 30 soniyada tushunish

> Bu repozitoriy — **AI agentlar** (Claude, GPT, Gemini, Cursor, Copilot, Cline, Windsurf va h.k.) uchun tayyor **"skill"** (ko'nikma) to'plami. Har bir skill — bu AI'ga ma'lum bir vazifani **professionallar darajasida** bajarishni o'rgatuvchi qo'llanma + kod + shablonlar.
>
> **Format:** `SKILL.md` — YAML frontmatter + Markdown ko'rsatmalar (Anthropic Agent Skills standarti).
>
> **Holat:** 🔒 **Read-Only** — repozitoriy ochiq, lekin **hech kim tahrirlay olmaydi**.

---

## 📖 Mundarija

- [Nima uchun bu repo?](#-nima-uchun-bu-repo)
- [Tez boshlash](#-tez-boshlash)
- [Kategoriyalar](#-kategoriyalar-19)
- [Skill nima? Anatomiya](#-skill-nima-anatomiya)
- [To'liq katalog](#-to'liq-katalog)
- [Qanday ishlatiladi](#-qanday-ishlatiladi)
- [Read-Only siyosati](#-read-only-siyosati)
- [Boshqa tillar](#-other-languages)
- [Hashtaglar](#-hashtaglar)
- [Litsenziya](#-litsenziya)

---

## 🎯 Nima uchun bu repo?

AI agentlar "aqlli", lekin **kontekst bilimsiz** — ular sizning loyihangiz qoidalarini, jamoa konventsiyalarini, texnologiya tafsilotlarini bilmaydi. **Skill** — bu bo'shliqni to'ldiruvchi vosita:

| Muammo | Skill yechimi |
|---|---|
| AI har safar boshqacha kod yozadi | Skill qat'iy konventsiya beradi → **izchil natija** |
| AI "yaxshi ko'rinadigan" lekin noto'g'ri kod yozadi | Skill real pattern'lar + anti-pattern'lar beradi |
| Har safar bir xil narsani tushuntirish kerak | Skill bir marta yoziladi → **doimo ishlaydi** |
| AI uzoq murakkab vazifada yo'l qo'yadi | Skill bosqichma-bosqich workflow beradi |
| Tokenlar behuda ketadi | Skill qisqa, aniq, maqsadli → **tejamkor** |

**Bu repo** — dunyo bo'ylab eng yaxshi ochiq manbali skill'larni **bir joyga yig'gan**, kategoriyalarga ajratgan va izohlagan **kutubxona**.

---

## 🚀 Tez boshlash

### 1️⃣ Reponi klonlash

```bash
git clone https://github.com/SudoDT/ai-uchun-skillar.git
cd ai-uchun-skillar
```

### 2️⃣ Kerakli skillni tanlash

```bash
# Kategoriyani ko'rish
ls "💻 Coding_Skills"

# Skill tarkibini ko'rish
ls "💻 Coding_Skills/thoughtbot-skills"
```

### 3️⃣ Skillni loyihangizga ulash

**Claude Code / Cline / Cursor uchun:**

```bash
# Variant A — loyiha ildiziga
mkdir -p .claude/skills
cp -r "💻 Coding_Skills/thoughtbot-skills" .claude/skills/

# Variant B — global (barcha loyihalar uchun)
#   Windows:      %USERPROFILE%\.claude\skills\
#   macOS/Linux:  ~/.claude/skills/
```

**VS Code Copilot uchun** — `.github/copilot-instructions.md` fayliga skill mazmunini qo'shing.

**ChatGPT / Gemini uchun** — `SKILL.md` mazmunini *Custom Instructions* / *System Prompt* sifatida joylashtiring.

### 4️⃣ AI'ga ayting

```
"thoughtbot-skills" skillidan foydalanib, shu loyihaga test yoz.
```

---

## 🗂 Kategoriyalar (19)

| Kategoriya | Fayl | Tavsif |
|---|---:|:---|
| ⭐ **Top_Skills** | 1,871 | Eng yuqori sifatli, tanlangan skill'lar — mashhur mualliflardan |
| 💻 **Coding_Skills** | 8,407 | Dasturlash: arxitektura, testlash, refaktoring, kod review |
| 🎯 **Special_Skills** | 7,330 | Ixtisoslashgan: CAD, tarjima, rejalashtirish, brauzer agentlari |
| 📦 **Mega_Catalogs** | 3,747 | Ulkan kataloglar — minglab skill'lar indeksi |
| 🔬 **Research_Science** | 2,439 | Ilmiy tadqiqot, ma'lumot yig'ish, akademik yozuv |
| 📝 **Writing_Content** | 2,099 | Matn, brend ovozi, marketing, rezyume, repetitorlik |
| 🎨 **UI_UX_Design** | 2,030 | Interfeys dizayni, taste, dizayn tizimlari |
| 🎬 **Video_AgentSkill** | 1,452 | Video generatsiya, montaj, animatsiya |
| ⚙️ **DevOps** | 922 | CI/CD, Kubernetes, Argo, infratuzilma |
| 📊 **Data_Finance** | 899 | Ma'lumot tahlili, FinOps, moliya modellari |
| 📊 **Slide_Presentation** | 187 | Taqdimotlar: Slidev, open-slide |
| 🌐 **AllInOne** | 66 | Universal, hamma narsani o'z ichiga olgan |
| 🔐 **Security** | 20 | AI xavfsizligi, Web3 xavfsizligi, Solana |
| 🖼️ **Image_AgentSkill** | 14 | Rasm generatsiyasi va tahrirlash agentlari |
| 🖼️ **Image_Model** | 5 | Diffusers va rasm modellari |
| 🧩 **skills** | 214 | Asosiy skill kutubxonasi (44 skill) |
| 🧩 **git skillar** | 214 | Yuqoridagining git-nusxasi |
| 🧩 **replica-skill-main** | 27 | Replica — 11 bosqichli mahsulot qurish tizimi |
| 🧩 **security-audit-skill-main** | 20 | Xavfsizlik auditi |

**Jami:** 19 papka · 11,588 ta papka · **29,910 ta fayl** · ~340 MB

---

## 🧬 Skill nima? Anatomiya

Har bir skill — bu papka. Ichida kamida `SKILL.md` bo'ladi:

```
my-skill/
├── SKILL.md              ← ASOSIY: YAML frontmatter + ko'rsatmalar
├── references/           ← (ixtiyoriy) chuqur bilim hujjatlari
│   ├── patterns.md
│   └── anti-patterns.md
├── examples/             ← (ixtiyoriy) ishlaydigan namunalar
│   └── demo.ts
├── scripts/              ← (ixtiyoriy) bajariladigan skriptlar
│   └── validate.py
└── assets/               ← (ixtiyoriy) shablonlar, svg, shriftlar
```

### `SKILL.md` tuzilishi

```markdown
---
name: fastapi-expert
description: FastAPI bilan production-darajadagi API yozish.
             Use when: building REST APIs, async endpoints,
             dependency injection, Pydantic validation.
---

# FastAPI Expert

## Qachon ishlatiladi
- Yangi REST API qurishda
- Async endpoint optimizatsiyasida

## Asosiy qoidalar
1. Har doim Pydantic model bilan validatsiya qil
2. Async I/O uchun `async def` ishlat
3. Dependency injection orqali DB sessiyasini bering

## Anti-pattern'lar
- ❌ `async def` ichida `time.sleep()` ishlatmang
- ❌ Route handler ichida biznes-logika yozmang
```

### Nega YAML frontmatter muhim?

`name` va `description` — AI **qachon** bu skillni ishga tushirishni shu yerdan biladi. `description` da **trigger so'zlar** ("Use when: ...") bo'lsa, skill to'g'ri paytda faollashadi. Bu — Anthropic Agent Skills standartining asosiy g'oyasi: **progressive disclosure** — AI avval faqat nom+tavsifni o'qiydi, kerak bo'lganda to'liq `SKILL.md` ni yuklaydi.

### Token tejamkorligi

| Fayl | Qachon o'qiladi | Token |
|---|---|---|
| `name` + `description` | Doim (metadata) | ~50 |
| `SKILL.md` to'liq | Skill faollashganda | ~800–3000 |
| `references/*.md` | Faqat kerak bo'lsa | ~2000+ |
| `scripts/*` | Faqat bajarilganda | 0 (kod ishlaydi) |

Shu sabab bu repo **o'qish uchun emas, ishlatish uchun** — AI o'zi kerakli qismini oladi.

---

## 📚 To'liq katalog

### ⭐ Top_Skills — 5 ta tanlangan kutubxona

| Skill | Muallif | Nima beradi |
|---|---|---|
| `addyosmani-agent-skills` | Addy Osmani (Google Chrome) | Performance, web vitals, frontend arxitektura |
| `emilkowalski-skills` | Emil Kowalski (Sonner, Vaul) | Animatsiya, mikro-interaksiya, React UI |
| `mattpocock-skills` | Matt Pocock (Total TypeScript) | TypeScript type-level dasturlash, DX |
| `obra-superpowers` | Jesse Vincent | Meta-skill'lar, agent workflow |
| `affaan-ECC` | Affaan | Keng qamrovli muhandislik skill'lari |

### 💻 Coding_Skills — 8 ta kutubxona

| Skill | Nima beradi |
|---|---|
| `awesome-llm-apps` | LLM ilovalar: RAG, agentlar, tool-calling pattern'lari |
| `thoughtbot-skills` | Rails/React testing, factory, TDD — jamoaviy tajriba |
| `unclebob-ub-mode` | Robert C. Martin — Clean Code, SOLID, "Uncle Bob mode" |
| `jsmastery-skills` | Zamonaviy JS/TS stack: Next.js, tRPC, Prisma |
| `vosslab-skills` | Ilmiy-hisoblash kodlash, ma'lumot quvurlari |
| `beginwithu-agent-skills` | Boshlovchilar uchun bosqichma-bosqich skill'lar |
| `fvadicamo-dev-skills` | DevOps + backend integratsiyasi |
| `skillet-escoffier` | Retsept-uslubidagi skill'lar (kompozitsiya) |

### 🎯 Special_Skills — 7 ta ixtisoslashgan

| Skill | Nima beradi |
|---|---|
| `text-to-cad` | Matndan 3D CAD modeli generatsiyasi |
| `translate-book` | Butun kitobni tarjima qilish quvuri (EPUB/PDF) |
| `brag-skill` | Natijalarni hujjatlashtirish, "brag document" |
| `browser-agent-blueprint` | Brauzer avtomatlashtirish agenti arxitekturasi |
| `planning-with-files` | Fayl-asosidagi rejalashtirish tizimi |
| `maieutic-tools` | Sokratik savol-javob orqali fikrlashni ochish |
| `borghei-claude-skills` | Claude-specific kengaytmalar, codebase onboarding |

### 🎨 UI_UX_Design · 📝 Writing_Content · 🔬 Research_Science

| Skill | Soha |
|---|---|
| `ui-ux-pro-max-skill` | To'liq UI/UX dizayn tizimi |
| `taste-skill` | Dizayn "did"ini o'rgatish — nima chiroyli, nima emas |
| `ui-craft-loop` | Iterativ UI sayqallash sikli |
| `brand-voice` | Brend ovozi va ohangini saqlash |
| `humanizer` | AI matnini insoniy qilish |
| `marketingskills` | Marketing strategiyasi, kopirayting |
| `ResumeSkills` | Rezyume yozish va optimallashtirish |
| `tutor-skills` | Repetitorlik, o'qitish metodikasi |
| `research-agent-skills` | Akademik tadqiqot agenti |
| `social-media-research` | Ijtimoiy tarmoq tadqiqoti |

### 📦 Mega_Catalogs · 🌐 AllInOne · 🖼️ Image

| Skill | Nima beradi |
|---|---|
| `awesome-claude-skills` | Claude skill'larining eng katta katalogi |
| `awesome-skills-gmh5225` | Muqobil katta katalog |
| `best-skills-linkly` | Kunlik yangilanadigan GitHub repo indeksi (CSV) |
| `LocalAI` | Mahalliy AI stack (all-in-one) |
| `imagine-skill` | Rasm generatsiyasi agenti |
| `diffusers` | HuggingFace Diffusers integratsiyasi |

### 🎬 Video · 📊 Data · ⚙️ DevOps · 🔐 Security

| Skill | Nima beradi |
|---|---|
| `OpenMontage` | Video montaj, animatsiya, hyperframes |
| `open-ai-video-agent` | Video agent quvuri |
| `slidev` / `open-slide` | Kod bilan taqdimot yaratish |
| `finance-skills` | Moliyaviy modellashtirish |
| `cloud-finops-skills` | Bulut xarajatlarini optimallashtirish |
| `awesome-api-skills` | API dizayni va integratsiya |
| `argo-skills` | ArgoCD / Argo Workflows |
| `apache-magpie` | Ma'lumot migratsiyasi |
| `agent-cooperator` | Ko'p agentli hamkorlik |
| `awesome-ai-security` | AI xavfsizligi (prompt injection, jailbreak) |
| `awesome-web3-security` | Web3/DeFi xavfsizlik auditlari |
| `safe-solana-builder` | Xavfsiz Solana dasturlash |

### 🧩 Asosiy kutubxona — 44 skill (`skills/`, `git skillar/`)

**Dasturlash:** `python-pro` · `fastapi-expert` · `async-python-patterns` · `python-testing-patterns` · `python-exe-packaging` · `sql-optimization-patterns` · `database-migrations` · `frontend-design` · `tailwind-design-system` · `vercel-react-best-practices` · `playwright-expert`

**AI / Agent:** `mcp-developer` · `rag-implementation` · `prompt-engineering-patterns` · `multi-llm-provider-router` · `unified-memory` · `continuous-learning-v2` · `token-budget-advisor` · `synthetic-users` · `eval-harness` · `agent-introspection-debugging`

**Sifat / Xavfsizlik:** `security-reviewer` · `safety-guard` · `verification-loop` · `debugging-wizard` · `skill-creator`

**Maxsus:** `deep-research` · `mirofish-simulation` · `sqlite-local-agent-db` · `telegram-telethon-automation` · `windows-desktop-automation` · `windows-desktop-e2e`

**Replica tizimi (11 bosqich):** `replica-recon` → `replica-design` → `replica-brand` → `replica-architect` → `replica-backend` → `replica-build` → `replica-test` → `replica-deploy` → `replica-launch` → `replica-diff` → `replica-entrepreneur`

---

## 🛠 Qanday ishlatiladi

### Usul 1 — To'g'ridan-to'g'ri ko'chirish

```bash
# Bitta skillni loyihaga
cp -r "🎨 UI_UX_Design/ui-ux-pro-max-skill" .claude/skills/

# Butun kategoriyani
cp -r "💻 Coding_Skills" .claude/skills/
```

### Usul 2 — Faqat kerakli skillni "chaqirish"

AI'ga aniq yo'l bering:

```
Shu faylni o'qi: 💻 Coding_Skills/thoughtbot-skills/SKILL.md
Va unga amal qilib, tests/ papkadagi testlarni to'ldir.
```

### Usul 3 — Submodule sifatida (git bilan)

```bash
git submodule add https://github.com/SudoDT/ai-uchun-skillar.git skills-vault
git submodule update --init --recursive
```

### Usul 4 — Faqat o'z skill'ingizni yaratish

`skills/skill-creator` skill'idan foydalaning:

```
skills/skill-creator/SKILL.md ni o'qi va menga
"postgres-tuning" nomli yangi skill yaratib ber.
```

### Mos keluvchi vositalar

| Vosita | Qanday |
|---|---|
| **Claude Code** | `.claude/skills/` papkasiga ko'chirish |
| **Cline / Roo** | `.clinerules/` yoki loyiha ildizida `SKILL.md` |
| **Cursor** | `.cursor/rules/` yoki `@` bilan faylni biriktirish |
| **GitHub Copilot** | `.github/copilot-instructions.md` |
| **ChatGPT** | Custom Instructions / GPT Knowledge fayllari |
| **Gemini** | System instruction + fayl biriktirish |
| **Windsurf** | `.windsurf/rules/` |
| **Aider** | `--read` bilan faylni kontekstga qo'shish |
| **Continue.dev** | `config.json` → `contextProviders` |

---

## 🔖 Repozitoriy ma'lumotlari

| Parametr | Qiymat |
|---|---|
| **Ko'rinish** | 🌍 Public (hammaga ochiq) |
| **Branch** | `main` (himoyalangan) |
| **Commitlar** | 20 |
| **Fayllar** | 29,910 |
| **Hajm** | ~340 MB |
| **Force-push** | ❌ Taqiqlangan |
| **Branch o'chirish** | ❌ Taqiqlangan |
| **Pull Request** | 1 tasdiq talab qilinadi |
| **Issues / Wiki / Projects / Discussions** | ❌ O'chirilgan |
| **Topics** | 20 ta (qidiruv uchun) |

### Topics — qidiruvda topilishi uchun

`ai` · `ai-agents` · `agent-skills` · `agentic-ai` · `anthropic` · `awesome-list` · `awesome-skills` · `claude` · `claude-code` · `claude-skills` · `cline` · `context-engineering` · `copilot` · `cursor` · `llm` · `mcp` · `open-source` · `prompt-engineering` · `python` · `rag`

---

## 🔒 Read-Only siyosati

> **Bu repozitoriy — faqat o'qish uchun. Hech kim tahrirlay olmaydi.**

Repozitoriy **ochiq (public)** — klonlash mumkin, lekin **hech kim `main` branch'ga push qila olmaydi**. Bu ataylab shunday sozlangan:

| Sozlama | Holat | Ma'nosi |
|---|---|---|
| **Visibility** | 🌍 Public | Hamma ko'ra oladi, yuklab oladi |
| **Collaborators** | ❌ Hech kim | Faqat egasi (`@SudoDT`) yozadi |
| **Forking** | ❌ O'chirilgan | Fork tugmasi ishlamaydi |
| **Issues** | ❌ O'chirilgan | Xato/so'rov yuborib bo'lmaydi |
| **Pull Requests** | ❌ Qabul qilinmaydi | Boshqa branch'dan ham merge yo'q |
| **Wiki / Projects / Discussions** | ❌ O'chirilgan | Faqat kod |

**Nega bunday?**

1. **Butunlik** — 29,910 fayl turli manbalardan; har kim o'zgartirsa, sifat buziladi
2. **Xavfsizlik** — skill'lar AI'ning xatti-harakatini boshqaradi; zararli o'zgartirish xavfli
3. **Barqarorlik** — skill'lar interfeysi o'zgarmasin (loyihalar shunga tayanadi)
4. **Manba aniqligi** — har bir skill asl muallifnikidan farq qilmasligi kerak

### Ruxsat etilgan ✅

- ✅ Klonlash: `git clone ...`
- ✅ Yuklab olish: `Code → Download ZIP`
- ✅ Shaxsiy nusxada o'zgartirish
- ✅ Loyihangizda ishlatish
- ✅ Yulduzcha (⭐ Star) qo'yish
- ✅ Havola bilan ulashish

### Taqiqlangan ❌

- ❌ `main` branch'ga to'g'ridan-to'g'ri push
- ❌ Pull Request ochish
- ❌ Issue ochish (o'chirilgan)
- ❌ Collaborator sifatida qo'shilish
- ❌ Repo sozlamalarini o'zgartirish

### Xato topsangiz?

Issue yo'q, lekin yo'l bor: reponi **fork** qiling (o'z akkauntingizga), tuzatishni o'zingizda qiling va ishlating. Rasmiy repo o'zgartirilmaydi.

---

## 🌍 Other Languages

### 🇬🇧 English

<details>
<summary><b>Click to expand — English description</b></summary>

**The Ultimate Multi-Language Agent Skills Collection**

This repository is a curated vault of **120+ AI agent skill libraries** for Claude, GPT, Gemini, Cursor, Copilot, Cline, and Windsurf. Each skill is a self-contained folder containing `SKILL.md` (YAML frontmatter + Markdown instructions) plus optional references, examples, scripts, and assets — following the Anthropic Agent Skills standard.

**Why it matters:** AI agents are smart but lack *your* project's conventions. A skill encodes professional patterns and anti-patterns so the AI produces consistent, correct, production-grade output — and does so token-efficiently via progressive disclosure.

**Quick start:**

```bash
git clone https://github.com/SudoDT/ai-uchun-skillar.git
cp -r "💻 Coding_Skills/thoughtbot-skills" .claude/skills/
```

**Status:** 🔒 **Read-Only** — public to view and clone, but **nobody can edit**. No collaborators, forking disabled, issues/PRs closed.

**Contents:** 19 categories · 11,588 folders · 29,910 files · ~340 MB

</details>

### 🇷🇺 Русский

<details>
<summary><b>Нажмите, чтобы раскрыть — описание на русском</b></summary>

**Абсолютный мультиязычный сборник навыков для ИИ**

Этот репозиторий — курируемое хранилище **более 120 библиотек навыков (skills)** для AI-агентов: Claude, GPT, Gemini, Cursor, Copilot, Cline, Windsurf. Каждый навык — отдельная папка с файлом `SKILL.md` (YAML frontmatter + Markdown-инструкции), а также опциональными справочниками, примерами, скриптами и ресурсами — по стандарту Anthropic Agent Skills.

**Зачем это нужно:** AI-агенты умны, но не знают конвенций *вашего* проекта. Навык кодирует профессиональные паттерны и анти-паттерны, чтобы ИИ выдавал стабильный, корректный, production-код — и делал это экономно по токенам благодаря progressive disclosure.

**Быстрый старт:**

```bash
git clone https://github.com/SudoDT/ai-uchun-skillar.git
cp -r "💻 Coding_Skills/thoughtbot-skills" .claude/skills/
```

**Статус:** 🔒 **Только чтение** — публичный для просмотра и клонирования, но **никто не может редактировать**. Нет соавторов, форки отключены, issues/PR закрыты.

**Содержимое:** 19 категорий · 11 588 папок · 29 910 файлов · ~340 МБ

</details>

### 🇹🇷 Türkçe

<details>
<summary><b>Genişletmek için tıklayın — Türkçe açıklama</b></summary>

**Yapay Zekâ için Nihai Çok Dilli Beceri Koleksiyonu**

Bu depo, Claude, GPT, Gemini, Cursor, Copilot, Cline ve Windsurf gibi **yapay zekâ ajanları** için **120'den fazla beceri (skill) kütüphanesinin** özenle seçilmiş bir arşividir. Her beceri; `SKILL.md` (YAML frontmatter + Markdown talimatları) ve isteğe bağlı referanslar, örnekler, betikler ve varlıklar içeren bağımsız bir klasördür — Anthropic Agent Skills standardına uygun olarak.

**Neden önemli:** YZ ajanları zekidir ama *sizin* projenizin kurallarını bilmez. Bir beceri, profesyonel desenleri ve anti-desenleri kodlayarak YZ'nin tutarlı, doğru ve üretim kalitesinde çıktı vermesini sağlar — üstelik progressive disclosure sayesinde token tasarrufuyla.

**Hızlı başlangıç:**

```bash
git clone https://github.com/SudoDT/ai-uchun-skillar.git
cp -r "💻 Coding_Skills/thoughtbot-skills" .claude/skills/
```

**Durum:** 🔒 **Salt Okunur** — herkese açık, klonlanabilir, ancak **hiç kimse düzenleyemez**. Katkıcı yok, fork devre dışı, issues/PR kapalı.

**İçerik:** 19 kategori · 11.588 klasör · 29.910 dosya · ~340 MB

</details>

---

## 🏷 Hashtaglar

<div align="center">

**Asosiy**

`#AISkills` `#AgentSkills` `#ClaudeSkills` `#PromptEngineering` `#LLM` `#AIAgents`
`#AnthropicSkills` `#SKILLmd` `#AgenticAI` `#ContextEngineering` `#ProgressiveDisclosure`
`#AIAutomation` `#MachineLearning` `#GenerativeAI` `#AITools` `#AIWorkflow`

**Vositalar**

`#ClaudeCode` `#Cline` `#Cursor` `#GitHubCopilot` `#Windsurf` `#ChatGPT`
`#Gemini` `#Codex` `#Aider` `#ContinueDev` `#RooCode` `#OpenAI` `#Anthropic`
`#MCP` `#ModelContextProtocol`

**Dasturlash**

`#Python` `#TypeScript` `#JavaScript` `#React` `#NextJS` `#FastAPI` `#Rust`
`#Go` `#Playwright` `#TailwindCSS` `#SQL` `#RAG` `#VectorDatabase`
`#CleanCode` `#SOLID` `#TDD` `#Refactoring` `#CodeReview` `#DevOps`

**Sohalar**

`#UIDesign` `#UXDesign` `#DesignSystem` `#Animation` `#VideoEditing`
`#DataScience` `#FinOps` `#Finance` `#Research` `#AcademicWriting`
`#ContentWriting` `#Copywriting` `#Marketing` `#SEO` `#Translation`
`#CyberSecurity` `#AppSec` `#Web3` `#Solana` `#PromptInjection`
`#TextToCAD` `#3DModeling` `#Diffusers` `#StableDiffusion` `#ImageGeneration`
`#Kubernetes` `#ArgoCD` `#CICD` `#CloudNative` `#Infrastructure`

**O'zbek / Turk**

`#OzbekTili` `#Uzbek` `#Uzbekistan` `#Turkce` `#YapayZeka` `#SuniyIntellekt`
`#Dasturlash` `#Programmalash` `#OchiqManba` `#OpenSource`

**Repo**

`#AwesomeList` `#AwesomeSkills` `#SkillCollection` `#ReadOnly` `#OpenSource`
`#DeveloperTools` `#Productivity` `#Automation` `#KnowledgeBase` `#CuratedList`

</div>

---

## ⚖️ Litsenziya

Bu repozitoriy **ikki qatlamli litsenziyaga** ega:

### 1. Repo tuzilishi va hujjatlari → **MIT**

Ushbu repozitoriyning tuzilmasi, `README.md`, kategoriyalash va izohlar — **MIT litsenziyasi** ostida. Batafsil: [`LICENSE`](./LICENSE)

### 2. Skill'lar va ularning kodi → **asl mualliflar litsenziyasi**

Har bir skill papkasi **o'z muallifiga** tegishli va **o'z litsenziyasi** ostida tarqatiladi. Har bir skill ichidagi `LICENSE` faylini tekshiring.

> ⚠️ **Muhim:** Bu repo — **agregator** (yig'uvchi). Biz skill'lar muallifi emasmiz. Har bir skill asl manbadan olingan va **o'zgartirilmagan**. Agar biror skill egasi o'z ishini bu yerdan olib tashlashni xohlasa — repo egasiga murojaat qilsin, darhol o'chiriladi.

### 3. Uchinchi tomon resurslari

- Shriftlar (`*.ttf`) — o'z litsenziyalari ostida (OFL va h.k.)
- Musiqa (`*.mp3`) — asl litsenziyalari ostida
- Rasmlar, SVG, video — asl litsenziyalari ostida

---

## 📊 Statistika

| Ko'rsatkich | Qiymat |
|---|---:|
| Kategoriyalar | 19 |
| Skill kutubxonalari | 120+ |
| Papkalar | 11,588 |
| Fayllar | 29,910 |
| Umumiy hajm | ~340 MB |
| Markdown fayllar | 16,311 |
| JSON | 3,732 |
| Python | 3,235 |
| TypeScript / JS | 790 |
| CSV | 2,426 |
| SVG | 958 |
| YAML | 491 |

---

## 🙏 Minnatdorchilik

Bu to'plamdagi barcha skill'lar **ochiq manbali hamjamiyat** tomonidan yaratilgan. Alohida rahmat:

Addy Osmani · Emil Kowalski · Matt Pocock · Jesse Vincent · Robert C. Martin · thoughtbot · Affaan · borghei · vosslab · jsmastery · fvadicamo · unclebob · beginwithu · skillet-escoffier — va **yana o'nlab mualliflarga**, ularsiz bu to'plam mavjud bo'lmasdi.

---

<div align="center">

### ⭐ Foydali bo'lsa — yulduzcha qo'ying!

**Bu repo — o'qish uchun emas, AI'ingizni professionallashtirish uchun.**

[⬆️ Yuqoriga](#-ai-uchun-skillar-to'plami)

<sub>Built with ❤️ by <a href="https://github.com/SudoDT">@SudoDT</a> · 2026</sub>

</div>
