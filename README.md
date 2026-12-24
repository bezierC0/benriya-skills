# Benriya Skills

**English** | [简体中文](README.zh-CN.md) | [日本語](README.ja.md)

**Benriya** (便利屋) is the Japanese word for a local shop that will take on almost any job. This is the AI version: whatever comes up in life in Japan, ask here first.

A personal collection of AI agent skills for people living and working across **Japan** and **China**.
Each skill is a self-contained folder with a `SKILL.md` (instructions + metadata) and optional `references/`, following the [Agent Skills](https://github.com/anthropics/skills) format. They work with Claude (Claude Code, claude.ai, Claude Desktop), and can be adapted to ChatGPT, Gemini and other assistants.

## Skills

### 🇯🇵 For Japan (`jp-*`)

| Skill | Description |
| --- | --- |
| [jp-legal-assistant](skills/jp-legal-assistant) | Self-check for legal issues under Japanese law before consulting a lawyer: contract review, labor disputes, real estate, demand letters (内容証明), responding to lawsuits, and drafting answers/briefs for self-represented litigation. |
| [jp-shihoshoshi](skills/jp-shihoshoshi) | Judicial scrivener (司法書士) areas: real-estate and inheritance registration (mandatory inheritance registration), wills, renunciation of inheritance, corporate registration, adult guardianship, deposits, summary court procedures. Answers cite statute text and public case law. |
| [jp-sharoshi](skills/jp-sharoshi) | Labor and social security attorney (社労士) areas: working hours and overtime pay, paid leave, dismissal, equal pay, harassment, work rules, workers' comp, employment insurance, health insurance and pensions. Answers cite statute text and Supreme Court cases. |
| [jp-gyoseishoshi](skills/jp-gyoseishoshi) | Administrative scrivener (行政書士) areas: residence status / visas, permanent residency, naturalization, business permits, company articles, demand letters. Answers cite statute text, Immigration Services Agency guidelines and public cases. |
| [jp-fudosan](skills/jp-fudosan) | Real estate (renting, buying, selling) without relying blindly on agents: move-in cost breakdown and negotiation, lease clauses, deposit and restoration disputes, mortgage budget, price checks, disclosure documents and contracts, brokerage fees. Answers cite statute text, case law and MLIT guidelines. |
| [jp-zeimu](skills/jp-zeimu) | Personal income tax and resident tax self-filing: whether you must file, year-end adjustment forms, 2026 deduction amounts, a refund self-check, deductions (medical, furusato nozei, mortgage, dependents), side jobs, sole proprietorship and blue return, invoice/consumption tax, stocks/NISA/crypto, e-Tax steps, amendments. Answers cite statute text, NTA materials and published rulings. |
| [jp-hoken](skills/jp-hoken) | Insurance (life, medical, cancer, savings/foreign-currency, fire, earthquake, auto) without relying blindly on agents: public coverage first, required coverage calculation, policy review, checking agent proposals, disclosure duty, cooling-off, surrender, claims and denied claims. Answers cite statute text, case law and FSA/industry ADR materials. |
| [jp-kuruma](skills/jp-kuruma) | Cars (buying, owning, selling) without relying blindly on dealers: quote breakdown and negotiation, used-car checks, loan/residual-value/lease total-cost comparison, order cancellation, defects, shaken inspection quotes, car taxes and registration, first steps after an accident, selling and post-contract price cuts. Answers cite statute text, case law and public guidance. |
| [jp-kaigo](skills/jp-kaigo) | Long-term care without leaving everything to care managers and facility sales: long-term care insurance application and appeals, care plan and benefit-limit checks, cost-reduction schemes, comparing nursing homes and their contracts and deposit refunds, accidents and abuse, care leave and benefits, dementia and guardianship. Answers cite statute text, case law and MHLW/municipal materials. |
| [jp-kosodate](skills/jp-kosodate) | Child-rearing and education without relying on daycare consultants or cram-school advice: birth benefits, maternity and parental leave and their payments, pregnancy discrimination, daycare admission points and strategy, fees and free childcare, child allowance, school enrollment aid, cram-school costs and contracts, high-school and university tuition support and scholarships. Answers cite statute text, case law and government materials. |
| [jp-kazoku](skills/jp-kazoku) | Marriage, separation and divorce without a lawyer: spousal support during separation, choosing agreed/mediated/court divorce, custody (including the 2024 joint-custody reform), child support and enforcement, visitation, property division and mortgaged homes, pension splitting, damages, divorce agreements and notarial deeds, domestic-violence protection. Answers cite statute text, case law and court materials. |
| [jp-souzoku](skills/jp-souzoku) | Inheritance and end-of-life planning without leaning on funeral or estate consultants: what to do after a death and by when, funeral quotes, survivor benefits, heirs and statutory shares, renouncing debts, estate division agreements, forced shares, whether inheritance tax applies, wills, lifetime gifts, guardianship contracts, posthumous-affairs contracts, closing a grave. Answers cite statute text, case law and government materials. |
| [jp-saimu](skills/jp-saimu) | Debt, arrears and getting back on your feet before answering a debt-relief ad: list and plan repayments, interest caps and overpaid interest, collection rules, statute of limitations, loan sharks, payment orders and garnishment, voluntary arrangement vs individual rehabilitation vs bankruptcy, fees and credit records, tax/pension/health-insurance arrears, student loans, public support. Answers cite statute text, case law and government materials. |
| [jp-kakei](skills/jp-kakei) | Household budgeting and long-term money planning without relying on sales-driven "free consultations": fixed costs, emergency fund, life-plan table, education and housing costs, NISA, iDeCo, checking a product you were offered, investment scams, pension timing, retirement lump sums. No stock picks. Answers cite statute text, case law and government materials. |
| [jp-keitai](skills/jp-keitai) | Compare Japanese mobile plans across the big carriers, their sub-brands and budget SIMs (MVNOs) on equal terms: a quick table by data volume, two-year totals using only the discounts you really qualify for, network quality, handset "1 yen" offers, roaming, number porting and cancellation. Prices are a dated snapshot that is re-checked against official pages. |
| [jp-kounetsu](skills/jp-kounetsu) | Lower the monthly bills you keep paying: electricity, gas (city and LP) and home internet. Reads your bill, compares yearly totals including fuel adjustment rather than unit prices alone, checks LP gas against the average, works out two-year fibre and home-router costs, cashback traps, moving, and cancelling after a doorstep sale. Prices are a dated snapshot that is re-checked against official pages. |
| [jp-iryouhi](skills/jp-iryouhi) | Pay less for medical care by using every public scheme: monthly caps under the August 2026 high-cost medical expense rules and the new yearly cap, unclaimed refunds within two years, hospital stay estimates, private-room fees you need not pay, extra charges on brand-name and OTC-like drugs, medical expense deduction, subsidies, and options when you cannot pay. No diagnosis or treatment advice. Answers cite statute text and government materials. |
| [jp-hojokin](skills/jp-hojokin) | Find the public money you only get if you apply, before the deadline: child allowance, single-parent and disability allowances, childbirth and childcare leave benefits, school and university support, rent assistance, job training and course subsidies, energy-saving renovation, newlywed support, and the worker support payment starting in FY2027. Covers how to search your municipality, apply-before-you-buy rules, tax treatment, appeals and benefit scams. For individuals and households, not businesses. |
| [jp-setsuyaku](skills/jp-setsuyaku) | **Start here if you want to spend less.** Paste your monthly spending and it picks the three things to cut first, ranked by first-year savings after switching costs, effort and deadlines, then hands each one to the matching skill. Handles directly what no other skill covers: subscriptions, unwanted recurring orders, bank fees, revolving-credit interest, NHK fees, water and groceries. Also says what not to cut. |
| [jp-tenshoku](skills/jp-tenshoku) | Career-change (転職) assistant for the Japanese job market: career inventory, 履歴書 / 職務経歴書 review, job posting evaluation, scout replies, interview prep, salary negotiation, resignation and post-resignation procedures (insurance, pension, tax). |
| [jp-tenshoku-it](skills/jp-tenshoku-it) | Industry add-on for IT / Web: SIer vs. in-house vs. SES, skill sheets and tech-stack résumés, coding tests and technical interviews, entering IT from another field. |
| [jp-tenshoku-manufacturing](skills/jp-tenshoku-manufacturing) | Industry add-on for manufacturing: design, production engineering, quality and production control roles, shift work and plant locations, certifications. |
| [jp-tenshoku-service](skills/jp-tenshoku-service) | Industry add-on for the service sector (retail, food service, hotels, customer-facing roles): store-manager careers, quantifying service results, moving to other industries. |
| [jp-tenshoku-medical-care](skills/jp-tenshoku-medical-care) | Industry add-on for healthcare, nursing care and welfare: facility types, qualification paths, night shifts and allowances, facility visits. |

### 🇨🇳 For Chinese users (`cn-*`)

Chinese-language skills for Chinese people, including Chinese residents in Japan. Each one is based on the matching `jp-*` skill, and the two link to each other.

| Skill | Description |
| --- | --- |
| [cn-gyoseishoshi](skills/cn-gyoseishoshi) | Chinese-language version of jp-gyoseishoshi for Chinese residents in Japan: work visas, permanent residency, naturalization and loss of Chinese nationality, Chinese notarial documents and apostille, starting a business. |
| [cn-shihoshoshi](skills/cn-shihoshoshi) | Chinese-language version of jp-shihoshoshi for Chinese residents in Japan: buying property as a foreigner, cross-border inheritance (which country's law applies, proving heirs without a koseki), setting up a company, small claims. |
| [cn-sharoshi](skills/cn-sharoshi) | Chinese-language version of jp-sharoshi for Chinese residents and Chinese-run employers in Japan: overtime pay, dismissal and its effect on visas, social insurance, pension lump-sum withdrawal, Japan–China social security agreement. |
| [cn-fudosan](skills/cn-fudosan) | Chinese-language version of jp-fudosan for Chinese residents in Japan: renting as a foreigner, buying without permanent residency, investment-condo sales traps, selling Japanese property from abroad. |
| [cn-zeimu](skills/cn-zeimu) | Chinese-language version of jp-zeimu for Chinese residents in Japan: claiming dependents living in China, non-permanent resident taxation of China income and assets, Japan–China tax treaty, leaving Japan, tax records for visa renewal and permanent residency. |
| [cn-hoken](skills/cn-hoken) | Chinese-language version of jp-hoken for Chinese residents in Japan: buying insurance as a foreigner, keeping policies after returning to China, Hong Kong insurance solicitation, disclosure of medical history from China. |
| [cn-kuruma](skills/cn-kuruma) | Chinese-language version of jp-kuruma for Chinese residents in Japan: converting a Chinese driving license (gaimen kirikae), Japan vs China traffic rules, car loans for foreigners, selling or deregistering a car before leaving Japan. |
| [cn-kaigo](skills/cn-kaigo) | Chinese-language version of jp-kaigo for Chinese residents in Japan: long-term care insurance for foreign residents, bringing elderly parents to Japan, caring for parents in China, Chinese-speaking services, low pensions and public assistance. |
| [cn-kosodate](skills/cn-kosodate) | Chinese-language version of jp-kosodate for Chinese residents in Japan: residence status, nationality and passport for a child born in Japan, giving birth in China, grandparents visiting, child allowance residence rules, Japanese vs Chinese vs international schools, scholarship eligibility for foreign nationals. |
| [cn-kazoku](skills/cn-kazoku) | Chinese-language version of jp-kazoku for Chinese residents in Japan: Japan–China marriage registration, governing law when both spouses are Chinese, recognition of a Japanese divorce in China, visa after divorce, child abduction risk (mainland China is not a Hague Convention party), collecting support from a spouse in China. |
| [cn-souzoku](skills/cn-souzoku) | Chinese-language version of jp-souzoku for Chinese residents in Japan: which country's inheritance law applies (renvoi), returning residence cards, repatriating remains, documents for heirs in China, property in China, inheritance tax scope for foreign residents, cross-border wills. |
| [cn-saimu](skills/cn-saimu) | Chinese-language version of jp-saimu for Chinese residents in Japan: how bankruptcy and unpaid taxes affect visa renewal, permanent residency and its revocation, leaving Japan with debts, loans in China, underground banking and selling bank accounts, public assistance for foreign residents. |
| [cn-kakei](skills/cn-kakei) | Chinese-language version of jp-kakei for Chinese residents in Japan: NISA, iDeCo and brokerage accounts when leaving Japan, pension lump-sum withdrawal vs keeping your pension, legal remittances between Japan and China, reporting assets in China, yen vs yuan, retiring in Japan or China. |
| [cn-keitai](skills/cn-keitai) | Chinese-language version of jp-keitai for Chinese residents in Japan: signing up with a residence card, handset instalments and remaining visa period, data roaming in China, using a phone bought in China, keeping your number while away, cancelling before leaving Japan. |
| [cn-kounetsu](skills/cn-kounetsu) | Chinese-language version of jp-kounetsu for Chinese residents in Japan: reading a Japanese bill, setting up utilities after arrival, phrases for phone calls, broadband contracts and remaining visa period, long trips home and leaving Japan, 220V appliances, shared flats. |
| [cn-iryouhi](skills/cn-iryouhi) | Chinese-language version of jp-iryouhi for Chinese residents in Japan: how to see a doctor and useful phrases, claiming for treatment during a trip to China, how unpaid insurance premiums and medical bills affect residence status, parents who fall ill on a short visit, dependants living in China. |
| [cn-hojokin](skills/cn-hojokin) | Chinese-language version of jp-hojokin for Chinese residents in Japan: which residence statuses qualify, effects on visa renewal and permanent residency, children living in China, the residence-status rules added to high school and university support, and phrases for the counter. |
| [cn-setsuyaku](skills/cn-setsuyaku) | Chinese-language version of jp-setsuyaku for Chinese residents in Japan: the real cost of sending money home, paying twice in Japan and China, long contracts and remaining visa period, savings "tricks" that put a visa or permanent residency at risk, and a glossary for reading Japanese statements. |

## Repository layout

```
benriya-skills/
├── README.md            # English
├── README.zh-CN.md      # 简体中文
├── README.ja.md         # 日本語
├── LICENSE
└── skills/
    ├── jp-legal-assistant/
    │   ├── SKILL.md
    │   └── references/
    ├── jp-shihoshoshi/
    ├── jp-sharoshi/
    ├── jp-gyoseishoshi/
    ├── jp-fudosan/
    ├── jp-zeimu/
    ├── jp-hoken/
    ├── jp-kuruma/
    ├── jp-kaigo/
    ├── jp-kosodate/
    ├── jp-kazoku/
    ├── jp-souzoku/
    ├── jp-saimu/
    ├── jp-kakei/
    ├── jp-keitai/
    ├── jp-kounetsu/
    ├── jp-iryouhi/
    ├── jp-hojokin/
    ├── jp-setsuyaku/
    ├── cn-gyoseishoshi/
    ├── cn-shihoshoshi/
    ├── cn-sharoshi/
    ├── cn-fudosan/
    ├── cn-zeimu/
    ├── cn-hoken/
    ├── cn-kuruma/
    ├── cn-kaigo/
    ├── cn-kosodate/
    ├── cn-kazoku/
    ├── cn-souzoku/
    ├── cn-saimu/
    ├── cn-kakei/
    ├── cn-keitai/
    ├── cn-kounetsu/
    ├── cn-iryouhi/
    ├── cn-hojokin/
    ├── cn-setsuyaku/
    ├── jp-tenshoku/                 # general
    │   ├── SKILL.md
    │   └── references/
    ├── jp-tenshoku-it/
    ├── jp-tenshoku-manufacturing/
    ├── jp-tenshoku-service/
    └── jp-tenshoku-medical-care/
```

Naming convention: `jp-` = skills for life and work in Japan (written in Japanese); `cn-` = Chinese-language skills for Chinese users, such as Chinese residents in Japan. A `cn-` skill based on a `jp-` skill keeps the same suffix (e.g. `jp-gyoseishoshi` ↔ `cn-gyoseishoshi`).

## Installation

### Claude Code

Copy a skill folder into your personal skills directory (or into a project's `.claude/skills/`):

```bash
git clone https://github.com/bezierC0/benriya-skills.git
cp -r benriya-skills/skills/jp-tenshoku ~/.claude/skills/
```

On Windows (PowerShell):

```powershell
Copy-Item -Recurse benriya-skills\skills\jp-tenshoku "$env:USERPROFILE\.claude\skills\"
```

### claude.ai / Claude Desktop

Zip the skill folder (or use a prebuilt `.skill` file if provided) and upload it under **Settings → Capabilities → Skills**.

### ChatGPT / Gemini / others

These skills contain no scripts and no external API dependencies, so they work anywhere:

1. Paste the body of `SKILL.md` (without the `---` front matter) into the custom instructions (Custom GPT, Project, Gem, …).
2. Upload the files in `references/` as knowledge files.
3. If file uploads aren't supported, paste the relevant reference file at the start of the conversation.

## Usage

Once installed, just talk naturally — the skill is triggered automatically by its description. For example:

- 「この業務委託契約書をレビューして」 → `jp-legal-assistant`
- 「職務経歴書を添削してほしい」 / "Help me evaluate this job posting in Japan" → `jp-tenshoku`

## Disclaimer

The output of these skills is general information and drafting assistance only. It is **not** legal, tax, or professional advice. Laws, systems and website features change frequently — always verify with official sources and consult a qualified professional (lawyer, 社会保険労務士, tax accountant, etc.) for your specific situation.

## Contributing

Issues and pull requests are welcome. When adding a skill:

- Use the `jp-` / `cn-` prefix to indicate the target users (see the naming convention above).
- Keep `SKILL.md` focused; move long reference material into `references/`.
- Never fabricate statutes, case law, or numbers — mark uncertain points as "to be verified".

## License

[MIT](LICENSE) © 2026 littleCatBaby
