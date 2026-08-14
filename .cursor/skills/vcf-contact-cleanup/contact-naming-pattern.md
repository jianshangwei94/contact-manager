# Contact Naming Patterns

Learned from: `所有联系人-cleaned contact.vcf`  
Corpus size: **2541** contacts (FN present on all)

Use this file with [SKILL.md](SKILL.md) when renaming for meaningful contact names.

---

## 1. Field layout (structural rule)

Every cleaned contact follows:

```text
N:;Full Name;;;
FN:Full Name
```

| Observation | Count |
|-------------|------:|
| Last / Middle / Prefix / Suffix empty | all |
| `FN` == First Name (`N` component 2) | 2541 / 2541 |

**Pattern:** one display string only — all meaning lives in First Name / `FN`, never split across Last Name.

---

## 2. Language mix (what names contain)

| Pattern | Approx. count | Meaning |
|---------|--------------:|---------|
| English person / place / misc | ~930 | Latin words, no strong Burmese-role start |
| Contains Burmese romanized words | ~743 | `Aye`, `Shwe`, `Aung`, `Kyaw`, `Htet`, … |
| Starts with Burmese role | ~400 | `Ko`, `Ma`, `Daw`, `U`, `Mg`, `Dr`… |
| Business English | ~160 | `Co`, `Ltd`, `Bank`, `Hotel`, `Trading`, `Service`… |
| Mixed Chinese + English/Burmese | ~158 | both scripts, usually **spaced** |
| Pure Chinese | ~85 | CJK only |
| Digits in name | ~50 | floors, wards, product codes |
| Myanmar script (မြန်မာ) | ~15 | romanized + native script |
| Leading `&` / `$` | strip those characters from names |

Average FN length ≈ **21** characters (range 1–69).

---

## 3. Burmese / Myanmar patterns

### 3.1 Role + name (OK — do not over-reorder)

**Form:** `Role + GivenName(s) [+ context]`

Common roles (first token frequency in corpus):

| Role | ~count |
|------|-------:|
| Ko | 175 |
| U | 79 |
| Ma | 77 |
| Daw | 54 |
| Mg / Dr / Dr. | ~10 each |

Examples:

- `Ko Aung Naing Oo Win Hlaing Home Broker`
- `Daw Toe Khin`
- `U Kyin Tun Si Pin Permit`
- `Ma Nyein Thaketa Electric Meter`

**Rule:** Burmese roles are okay. Prefer **spacing only** (`KoMichael` → `Ko Michael`). Keep role at the front.

### 3.2 Common romanized Burmese name words

Frequent tokens: `Aye`, `Shwe`, `Aung`, `Kyaw`, `Min`, `Tun`, `Win`, `Htet`, `Phyo`, `Oo`, `Lay`, `Myint`, `Moe`, `Soe`, `Naing`, `Lin`, `San`, `Khin`, `Su`, `Zaw`, `Hlaing`, `Thiri`, `Nyein`, …

These are **normal name parts**, not English brands — do not “brand-reorder” them.

### 3.3 Person + job / place context (~530 names)

**Form:** `PersonName + JobOrPlace`

Context words often appear after the person:

`Broker`, `Pawnshop`, `Electric`, `Meter`, `Repair`, `Seller`, `Manager`, `Maid`, `Friend`, `Customer`, `Hotline`, `Service`, `Trading`, `Restaurant`, `Hotel`, `Bank`, `Shop`, `Engineer`, `Owner`, …

Examples:

- `Electrician Ko Ngag Lay`
- `Htet Aung Graphic Designer`
- `Ko Kyaw Moe Pawnshop neighbourhood`

**Rule:** Keep person (and role) first; context after. Meaningful order = who, then what/where.

### 3.4 Native Myanmar script

**Form:** `Romanized Name + မြန်မာစာ` or reverse

Examples:

- `Bilal Car Aircon ဘီလား`
- `Aung Tun Ko ဒုရဲအုပ်`
- `Top Hill ရေချိုးခန်းသုံးပစ္စည်း`

**Rule:** Keep both parts; ensure a **space** between Latin and Myanmar script. If unsure of order, ask.

---

## 4. Chinese patterns (Option1)

### 4.1 Short person names (joined)

**Form:** `姓 + 名` as one string (2–4 Han characters), no space.

Examples: `陈秀香`, `杨惠明`, `叶清河`, `张智为`, `廖雯雯`, `喜洋洋`, `陈美淑`

**Chinese Order Option1:** if spaced parts were `名… 姓`, reorder to `姓+名` joined:

| Before (spaced) | After (Option1) |
|-----------------|-----------------|
| `美 淑 陈` | `陈美淑` |
| `清河 叶` | `叶清河` |
| `洋 喜洋` | `喜洋洋` |

### 4.2 Chinese + note / org (keep space; careful)

Examples: `简阿姨 南友`, `吴老师 吴远顺`, `中国移动 营业厅`, `张老师 福星`

**Rule:** Title/org tails (`老师`, `阿姨`, `营业厅`, `南友`, `客服`, `热线`…) are **not** surnames. Do not Option1-flip these without asking.

### 4.3 Mixed Chinese + Latin/Burmese (~158)

Almost all are **spaced** between scripts (`struct_zh_en_spaced`).

Two common orders:

**A. Chinese first, then Latin/Burmese** (~56)

- `曾宝春 Win Lae Yee Phyo`
- `伍丽彬 Lily`
- `郭旺贵 U Mg Mg Fortune Teller`
- `简尚全 Aung Kyaw Myo` (surname-front mixed)

**B. Latin/Burmese first, then Chinese** (~101)

- `Joe Wang 王耀宗`
- `Moe Lay 明月`
- `San Win 治湾`
- `U Chan Tun 巴丹金牌买卖批发商店`
- `Ko Myo 陈小将`

**Rule:** Always space Latin ↔ Chinese. Prefer Option1 when a single-character Chinese surname is clearly at the end (`尚全 Kyaw 简` → `简 尚全 Kyaw`). If both sides look like full names, ask before swapping.

---

## 5. English / brand patterns

### 5.1 Brand before type (meaningful)

Preferred:

- `KBZ Bank …` / `AYA Bank …`
- `Olympic Battery Sale`
- `Bread Talk Myanmar`
- `Butane Gas Filler`

Not: `BankKBZ`, `BatteryOlympic`, `TalkBread`, `GasButane`.

### 5.2 Capitalize English words

**English word always Capitalize first letter**

- `ok dollar` → `Ok Dollar`
- `win lett mying tailor` → `Win Lett Mying Tailor`
- `ko aung naing` → `Ko Aung Naing`

Do not change Chinese or Myanmar-script characters.

### 5.3 ALL-CAPS brand names

**Some Brand name CCTV, MRTV-4 keep All cap letter**

Keep these (and similar known acronyms) in ALL CAPS:

`CCTV`, `MRTV-4`, `MRTV`, `KBZ`, `AYA`, `MPT`, `IMCS`, `YCDC`, `ADSL`, `FTTX`, `MMQR`

Example: `9 MRTV-4 Digital Showroom` — `MRTV-4` stays ALL CAPS.

If unsure whether a token is an ALL-CAPS brand — ask first.

### 5.4 Remove `&` and `$`

**remove (&, $) character** — delete those characters only; keep the rest of the name; collapse spaces.

| Before | After |
|--------|--------|
| `& Ko Lay Paper Stationery` | `Ko Lay Paper Stationery` |
| `$OK Care` | `OK Care` |
| `Alan Kurniawan Color & Comfort` | `Alan Kurniawan Color Comfort` |

Do not delete the contact.

### 5.5 Business suffix words

`Co`, `Ltd`, `Limited`, `Company`, `Trading`, `Service`, `Center`, `Shop` often appear at the end — keep brand/person first, legal form last when clear.

### 5.6 Moved tags at end (~31)

Some names end with tags formerly glued in front: `Bill`, `Home`, `Body`, `Five`, `Cake`, `Head`, `Eain`, …

Example: `Ko Yin Min Oo Maintainess Manager Bill`

**Rule:** Person/role first; tag last is acceptable when the tag is not part of the real name.

---

## 6. Spacing rules (from cleaned corpus)

Cleaned names are mostly already spaced. Remaining glued camelCase is rare (≈2 protected brands like `iMyanmar`, `iBanking`).

When fixing dirty input, apply:

1. Split `aB` camelCase → `a B` (protect whole tokens: `iMyanmar`, `iBanking`, `IMCS`, …)
2. Space Latin ↔ Chinese / Myanmar script
3. Soft split `13St` → `13 St` (digit + Capital word)
4. Avoid destroying `2nd`, `B2B`, `4TV` with blind digit splits

---

## 7. Canonical templates (cheat sheet)

```text
1) Burmese person
   Ko|Ma|Daw|U|Mg + NameTokens [+ Job/Place]

2) Chinese person (Option1)
   姓名          (2–4 chars joined)
   姓 LatinName  (surname front when clear)

3) Mixed
   ChineseName Latin/BurmeseTokens
   Latin/BurmeseTokens ChineseNameOrNote
   (always spaced between scripts)

4) Brand
   Brand + Type + [Branch/Location]
   e.g. KBZ Bank Thaketa

5) Business name
   Brand + Type + Location
   (no leading & or $)

6) Native Myanmar
   Romanized … မြန်မာ …
```

---

## 8. Decision guide (with skill options)

| Situation | Action |
|-----------|--------|
| Missing spaces / camelCase | Add spaces |
| Clear Chinese spaced `名 姓` | **Chinese Order Option1** |
| `Ko` / `Aye` / `Shwe` / roles | **Burmese roles okay** — space, don’t over-reorder |
| `BankKBZ` / `TalkBread` / similar | **English brand** — space + reorder to Brand Type |
| English words not title-cased | **Capitalize first letter** |
| Brand acronyms `CCTV`, `MRTV-4`, … | **Keep All cap letter** |
| `&` or `$` in the name | **Remove those characters**; keep the rest |
| Title/org Chinese (`老师`, `南友`, `营业厅`) | **Ask before editing** |
| Unclear brand vs person order | **Ask before editing** |
| Unsure of any rename | **Ask before editing** |

---

## 9. Source snapshot

- File: `所有联系人-cleaned contact.vcf`
- Contacts: 2541
- Naming state: First-Name-only, largely spaced, multilingual (EN + Burmese romanization + Chinese + some Myanmar script)
