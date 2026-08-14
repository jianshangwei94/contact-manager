---
name: vcf-contact-cleanup
description: >-
  Clean and normalize Apple/vCard (.vcf) contacts: Last Name into First Name
  (including Chinese); remove () 【】 []; meaningful names (spaces, reorder;
  Chinese Option1; Burmese roles OK; English brand space+reorder; Capitalize
  English; ALL-CAPS brands CCTV / MRTV-4; remove & $); Myanmar +95 to 09 (keep
  other country codes). Duplicate phones/names: longest-name suggestion, Always
  ask which name to keep. Same name with Different order (Chinese English or
  Brand Name) is the same contact. Same phone but different contact: ask user
  action let user make choice. If contact name properties are the same, merge
  the contact person. Different names sharing a phone: notify first (Always do
  this; double-check). Ask when unsure; ask before delete; preserve PHOTO;
  report Total Contact after every action. Learn contact-naming-pattern.md
  before renaming. Use when editing .vcf files, contact names, Last/First Name,
  brackets, Burmese/Chinese names, duplicate phones, photos, or +95 / 09.
---

# VCF Contact Cleanup

Apply these rules when cleaning or rewriting `.vcf` contact files.

## Hard rule

**Make Sure do not delete the entire contact**

- Never remove a `BEGIN:VCARD` … `END:VCARD` block because of a name or phone fix.
- Input contact count must equal output contact count unless the user explicitly asks to filter/delete/merge.
- Prefer writing a new output file; keep the source file unless the user asks to overwrite.

**Let me know first before deleting any contact**

- If any step would delete, filter out, or drop contacts, **stop and ask the user first**.
- Do not delete until the user confirms.
- Show how many contacts would be removed and why (examples) before proceeding.

**Always do this action — different names, shared phone**

- if different contact name but phone number have one of the same number let me know first before merging and deletions.
- **Double check it** every time (normalize phones first: `+95`/`959`/`09` as the same number).
- **Always do this action** — never skip, even if the user said “merge all” in a previous step of the same task.
- Report every group: shared phone(s), each different contact name, then wait. Do not merge or delete until the user confirms that group.

**Merging rules**

- The same name with Different order whatever chinese english or Brand Name
- The same phone number but different contact ask user action let user make choice
- check contact name of its properties if properties are are the same merge the contact person

**every action show up the result of Total Contact and summarize what make changes**

- After every action, report Total Contact (before and after) and a short summary of what changed.

**when need to rename — learn pattern first**

- When need to rename the name of the contact, learn my pattern firstly from [contact-naming-pattern.md](contact-naming-pattern.md) and then proceed the editing.
- **if there is not sure to naming them let me know first** — do not guess; ask before editing unsure names.

## Rules (verbatim)

- move the last name field to first name field to each contacts even chinese word

- check the contact name if there is () edit and rename the contact name and remove bracket only

- 【】 also to be remove (remove bracket characters only; keep the text inside)

- [] also to be remove (remove bracket characters only; keep the text inside)

**Make Sure do not delete the entire contact**

- if there is +95 start with -> make this format 09

- Other country code keep it original

- Let me know first before deleting any contact

- if different contact name but phone number have one of the same number let me know first before merging and deletions. Double check it

**Always do this action**

- every action show up the result of Total Contact and summarize what make changes

- Check each of the contact that should not contain the same phone number to each person of contact.

- if there is photo keep it original do not make any changes

- when there is duplicate phone number or duplicate contact name, always merging it with the longest contact name of the phone number

- Always ask to which contact name I would prefer to keep

- The same name with Different order whatever chinese english or Brand Name

- The same phone number but different contact ask user action let user make choice

- check contact name of its properties if properties are are the same merge the contact person

- rename the contact name if there is need space add space. Check the contact name meaningful word if there is need to reorder -> reorder it. I want meaningful Contact name.

- contact name sometime would contain burmese word such as (Aye, Shwe, Ko) and so on. and sometime it might contain chinese character.

- if not sure ask me before editing

Options are

- Chinese Order Option1

- Burmese rols is okay

- English word should be meaningful brand fix space and reorder list

- English word always Capitalize first letter

- Some Brand name CCTV, MRTV-4 keep All cap letter

- remove (&, $) character

- when need to rename the name of the contact learn my pattern firstly from contact-naming-pattern.md and then proceed the editing.

- if there is not sure to naming them let me know first

## 1. Move Last Name → First Name (including Chinese)

vCard `N` format: `Last;First;Middle;Prefix;Suffix`

For every contact:

1. Read `N` and `FN`.
2. Move Last Name into First Name.
3. Clear Last Name.
4. Also clear Middle / Prefix / Suffix into the single First Name so nothing remains outside First Name.
5. Set First Name to the full display name (prefer trimmed `FN`), including Chinese / mixed-script names.
6. Leave `FN` text content equivalent (trimmed); do not drop Chinese characters.

Target shape:

```text
N:;完整姓名;;;
FN:完整姓名
```

Examples:

| Before `N` | After `N` |
|---|---|
| `Insane;KoMichael Moe;;;` | `;KoMichael Moe Insane;;;` (or `;` + full `FN` + `;;;`) |
| `简;尚全;Kyaw;;` | `;尚全 Kyaw 简;;;` / sync to `FN` |
| `;;;;` with `FN:刘千惠` | `;刘千惠;;;` |

Verify after: Last / Middle / Prefix / Suffix are all empty; First Name matches `FN` for every contact that has `FN`.

## 2. Remove brackets from names only

When a contact name contains `()`, fullwidth `（）`, `【】`, or `[]`:

1. Edit / rename the contact name.
2. **Remove bracket characters only** — keep the text that was inside.
3. Collapse extra spaces afterward.
4. Update both `FN` and `N` name components.
5. Do **not** delete the contact.

**【】 also to be remove** — same rule as `()`: strip `【` and `】` only; keep inner text.

**[] also to be remove** — same rule: strip `[` and `]` only; keep inner text.

Examples:

| Before | After |
|---|---|
| `KoMichael Moe ( Car Workshop By Insane)` | `KoMichael Moe Car Workshop By Insane` |
| `(KhinHoney Chin Lay)` | `KhinHoney Chin Lay` |
| `中国移动 （营业厅）` | `中国移动 营业厅` |
| `U Tun Lin (Construction and Decoration` | `U Tun Lin Construction and Decstructions` |
| `A Bank 【Shwe Taung Tan Branch】` | `A Bank Shwe Taung Tan Branch` |
| `【金窝药店】 Ohh Shwe` | `金窝药店 Ohh Shwe` |
| `Fatherland[FTL]` | `Fatherland FTL` |
| `Win lett mying [tailor]` | `Win Lett Mying Tailor` |

## 3. Myanmar phone: `+95` → `09`

For each `TEL` value:

1. If the number is Myanmar / starts with `+95` (also treat bare `95` / `959…` local variants of the same country code as Myanmar when clearly Myanmar mobile/landline):
   - Rewrite to local `09…` format (digits, typically `09` + national number without country code).
2. **Other country code keep it original** (`+1`, `+86`, `+66`, etc. unchanged).
3. Do not delete contacts that only needed phone rewriting.
4. Prefer keeping one clean local form; avoid leaving both `+95…` and `09…` duplicates on the same card when normalizing.

Examples:

| Before | After |
|---|---|
| `+95 9 795 788102` | `09795788102` |
| `+959795788102` | `09795788102` |
| `+1 (650) 758-7733` | unchanged |
| `+86 130 5521 0838` | unchanged |

## 4. Check duplicate phone numbers across contacts

**Check each of the contact that should not contain the same phone number to each person of contact.**

Goal: after normalization, no phone number should be shared by two different contacts (each phone number belongs to only one person/contact).

Steps:

1. Normalize phones for comparison (apply `+95` → `09` rules first; strip spaces/dashes).
2. Treat `09…`, `959…`, and `+95…` of the same national number as the same phone.
3. Other country codes: compare by digits (keep display original unless rewriting Myanmar).
4. Find phones that appear on **2+ different contacts**.
5. Also note if the **same contact** lists the same number twice (intra-contact duplicate lines).
6. Report the duplicate groups with contact names — do **not** delete or merge yet.
7. **Let me know first before deleting any contact** (or merging). Wait for user confirm before any remove/merge.

**Always do this action:** if different contact name but phone number have one of the same number let me know first before merging and deletions. **Double check it.**

- Sharing **even one** phone (after normalize) is enough.
- **The same name with Different order whatever chinese english or Brand Name** — same tokens, different word order, still counts as the **same contact name** (not a “different contact”). Compare names as an order-independent token set after trim / case-fold / collapse spaces (Chinese characters, English words, and brand words all included). Examples: `Green Electronic Store` = `Electronic Green Store`; `Cake Boss Yangon` = `Boss Cake Yangon`; `简 尚全 Kyaw` = `尚全 Kyaw 简`.
- Names that are **not** the same even after that order-insensitive compare count as **different contact name**.
- **The same phone number but different contact ask user action let user make choice** — list the phone(s) and every distinct name; wait. Do not merge/delete those cards until the user chooses (merge / keep separate / which name).
- **check contact name of its properties if properties are are the same merge the contact person** — compare identifying vCard properties (normalized TEL, EMAIL, ORG, ADR, URL). If the name is the same (including different order) **and** those properties are the same (equal sets, or one card’s properties are a subset of the other), merge into one person. Suggest the longest `FN`; still **Always ask to which contact name I would prefer to keep** before applying the keep-name.
- Same display name + same phone: still report Total Contact first; do not silent-merge until the keep-name is chosen.

Report format:

```text
Total Contact: <n>
Summary:
- Unique phones: <n>
- Phones shared by 2+ contacts: <n>
- Contacts involved in cross-contact duplicates: <n>
- Intra-contact duplicate TEL lines: <n> contacts

Duplicate groups:
- <phone> (<k> contacts)
  - Name A
  - Name B
  - same-name different order: yes/no
  - properties same: yes/no
  - action: merge (ask keep-name) | ask user choice
```

If user asks to fix uniqueness (merge):

1. **Always do this action first:** double-check phones; list groups where **names differ** (after the order-insensitive same-name check) but **at least one phone is the same**. **The same phone number but different contact ask user action let user make choice.** Wait for confirm before merging or deletions.
2. Auto-propose merge (still ask keep-name) when **check contact name of its properties if properties are are the same merge the contact person** — same name including **The same name with Different order whatever chinese english or Brand Name**, and TEL/EMAIL/ORG/ADR/URL match or one is a subset.
3. Propose merge plan (which contacts merge vs which need a user choice).
4. Ask for confirm first (**Let me know first before deleting any contact**).
5. **Always ask to which contact name I would prefer to keep**
   - List every candidate name in the duplicate group (include both orders when tokens match).
   - Suggest the **longest** name as default (see next rule), but **do not apply a name until the user chooses**.
   - Wait for the user’s preferred keep-name (or “use longest”) before merging that group.
6. **when there is duplicate phone number or duplicate contact name, always merging it with the longest contact name of the phone number**
   - Default recommendation only: longest `FN` by character length after trim.
   - If the user picks a different name, keep the user’s choice.
   - Non-kept names may be saved as aliases in `NOTE`.
7. Only then merge; keep combined unique phones/emails/addresses/URLs/orgs.
8. Report Total Contact before → after and summarize merges.
9. **if there is photo keep it original do not make any changes** — preserve `PHOTO` from the card that has a photo (prefer the kept-name card’s photo if it has one; otherwise keep another card’s original photo unchanged — never re-encode).

Also merge when **duplicate contact names** match (same `FN` after trim/case-fold, **or** same tokens in different order for Chinese / English / Brand Name), still **Always ask to which contact name I would prefer to keep** (longest as suggestion only).

Ask format example:

```text
Duplicate phone: 098617668
Candidate names:
  1. Daw Hmwe 欣慧  (suggested: longest)
  2. daw hmwe 2
  3. daw hmwe
  4. daw ni ni swe daw hmwe
Which contact name do you prefer to keep? (number / exact name / "longest")

Same name, different order (Brand) — properties match, propose merge:
  1. Green Electronic Store  (suggested: longest)
  2. Electronic Green Store
Which contact name do you prefer to keep?

Same phone, different contact — ask user action let user make choice:
Phone: 09772889922
  1. Pun Hlaing Hospital  (suggested: longest)
  2. Pun Hlaing Taw Win
Merge, keep separate, or pick keep-name?
```

## 5. Keep photos original

**if there is photo keep it original do not make any changes**

- If a contact has `PHOTO` (or Apple photo-related fields), copy them through unchanged.
- Do not delete, resize, re-encode, reformat, or rewrite photo payloads during name/phone cleanup.
- When rebuilding a vCard for name/phone edits only, preserve original `PHOTO` lines byte-for-byte when possible.
- When merging contacts (only after user confirm): keep the photo from the primary/kept contact; do not invent or alter photo data. If multiple photos exist and choice is unclear, ask the user first.

## 6. Meaningful contact names (space + reorder)

**rename the contact name if there is need space add space. Check the contact name meaningful word if there is need to reorder -> reorder it. I want meaningful Contact name.**

**contact name sometime would contain burmese word such as (Aye, Shwe, Ko) and so on. and sometime it might contain chinese character.**

**if not sure ask me before editing**

### Required before any rename

1. **Read [contact-naming-pattern.md](contact-naming-pattern.md) first** (every rename session).
2. Learn my pattern firstly from that file, then proceed the editing.
3. Match proposed renames to the templates there (Burmese role, Chinese Option1, mixed, brand, Myanmar script, Title Case, ALL-CAPS brands, no `&`/`$`).
4. **if there is not sure to naming them let me know first** — list unsure names with options; wait for the user; do not edit those yet.
5. Only then apply clear renames; sync `FN` + `N`; preserve `PHOTO`; never delete contacts.

### Options (user defaults)

- **Chinese Order Option1**
- **Burmese rols is okay**
- **English word should be meaningful brand fix space and reorder list**
- **English word always Capitalize first letter**
- **Some Brand name CCTV, MRTV-4 keep All cap letter**
- **remove (&, $) character**

### How to apply

1. **Spaces first**
   - Split camelCase / glued words: `KoMichael` → `Ko Michael`, `FriendCake` → `Friend Cake`.
   - Insert space between Latin and Chinese: `San Win治湾` → `San Win 治湾`.
   - Protect whole brand tokens (`iMyanmar`, `iBanking`, `IMCS`, etc.) — do not split inside them.
   - Do **not** blindly split every digit/letter (avoid breaking `2nd`, `B2B`, `4TV` badly).

2. **Chinese Order Option1**
   - For clear person names with spaced Chinese parts, move surname to the front and join:
     - `美 淑 陈` → `陈美淑`
     - `清河 叶` → `叶清河`
     - `洋 喜洋` → `喜洋洋`
     - Mixed: `尚全 Kyaw 简` → `简 尚全 Kyaw`
   - Skip title/org phrases when unsure (`老师`, `南友`, `营业厅`, `秘书`, …) — **ask first**.
   - Do not invent wrong flips like `Moe Lay 明 月` → `月 Moe Lay 明`; prefer `Moe Lay 明月` or ask.

3. **Burmese roles is okay**
   - Words like `Aye`, `Shwe`, `Ko`, `Ma`, `Daw`, `Mg`, `U`, `Aung`, `Kyaw`, … are normal.
   - Usually only add spaces (`KoMichael` → `Ko Michael`); do not aggressively reorder Burmese person names.
   - Tags stuck before roles may move after the person: `Bill Ko Yin Min Oo …` → `Ko Yin Min Oo … Bill` (when clearly a tag).

4. **English meaningful brand — fix space and reorder**
   - Make brand order natural, e.g.:
     - `BankKBZ ibanking` → `KBZ Bank iBanking`
     - `BatteryOlympic Sale` → `Olympic Battery Sale`
     - `TalkBread Myanmar` → `Bread Talk Myanmar`
     - `GasButane Filler` → `Butane Gas Filler`
   - Only apply **known/clear** brand reorders. If unsure (Hotel/Attorney/Cafe swaps, etc.) — **ask first**.

5. **English word always Capitalize first letter**
   - Title-case English words: `ok dollar` → `Ok Dollar`, `win lett mying` → `Win Lett Mying`.
   - Do not change Chinese or Myanmar-script characters.
   - Burmese romanized names still get first-letter caps (`ko aung` → `Ko Aung`).

6. **Some Brand name CCTV, MRTV-4 keep All cap letter**
   - Keep known acronym/brand tokens in ALL CAPS, including: `CCTV`, `MRTV-4`, `MRTV`, `KBZ`, `AYA`, `MPT`, `IMCS`, `YCDC`, `ADSL`, `FTTX`, `MMQR`.
   - If unsure whether a token is an ALL-CAPS brand — **ask first**.
   - Do not force ALL CAPS on normal English words.

7. **remove (&, $) character**
   - Delete `&` and `$` from the contact name; keep the other text.
   - Collapse extra spaces afterward.
   - Examples: `& Ko Lay Paper Stationery` → `Ko Lay Paper Stationery`; `$OK Care` → `OK Care`.
   - Do not delete the contact.

8. After renames: sync `FN` and `N` First Name (`N:;Name;;;`); preserve `PHOTO`; never delete contacts.

9. Report Total Contact + how many names changed + examples; list skipped/unsure names for user decision.

**Pattern reference:** [contact-naming-pattern.md](contact-naming-pattern.md) is mandatory reading before renaming — learn patterns first, then edit; if not sure to naming them, let the user know first.

## Workflow checklist

```text
Task Progress:
- [ ] Count input contacts (Total Contact before)
- [ ] Remove () / （） / 【】 / [] from FN + N (brackets only); preserve PHOTO unchanged
- [ ] Report Total Contact + summary of bracket renames
- [ ] Move Last (+ Mid/Prefix/Suffix) into First Name; include Chinese; preserve PHOTO
- [ ] Report Total Contact + summary of Last→First moves
- [ ] BEFORE rename: read contact-naming-pattern.md and learn patterns
- [ ] Meaningful names: add spaces; Chinese Option1; Burmese roles OK; English brand reorder; Capitalize English; keep ALL-CAPS brands (CCTV, MRTV-4); remove & and $
- [ ] if there is not sure to naming them let me know first (ask; do not edit unsure yet)
- [ ] Proceed editing only clear matches; then report Total Contact + name-fix summary (+ unsure list)
- [ ] Normalize +95 TEL → 09; leave other country codes; preserve PHOTO
- [ ] Report Total Contact + summary of phone rewrites
- [ ] Check no same phone number shared across different contacts
- [ ] Same name, different order (Chinese / English / Brand Name) = same contact — propose merge if properties match
- [ ] ALWAYS: the same phone number but different contact — ask user action let user make choice; do not merge/delete yet. Double-check it.
- [ ] check contact name of its properties; if properties are the same, merge the contact person (ask keep-name first)
- [ ] Report Total Contact + duplicate-phone-number summary (no delete yet)
- [ ] If any delete/filter/merge is requested: ask user first, then wait for confirm
- [ ] Always ask to which contact name I would prefer to keep (suggest longest)
- [ ] On merge: use user-chosen name (default suggestion = longest)
- [ ] Count output contacts == input contacts (unless user confirmed deletes/merges)
- [ ] Verify PHOTO fields were not modified
- [ ] Spot-check Chinese / Burmese / English brand names and mixed +95 / +other numbers
```

## After every action — required report

Always show:

```text
Total Contact: <before> → <after>
Summary:
- <what changed, with counts>
- <what did not change / left unchanged>
```

Examples:

```text
Total Contact: 2624 → 2624
Summary:
- Renamed 581 names (removed brackets only; text kept)
- No contacts deleted
```

```text
Total Contact: 2624 → 2624
Summary:
- Moved Last Name → First Name on 1120 contacts (including Chinese)
- Collapsed Mid/Prefix/Suffix into First Name on 268 contacts
- No contacts deleted
```

```text
Total Contact: 2624 → 2624
Summary:
- Converted 340 TEL values from +95… to 09…
- Left other country codes unchanged
- No contacts deleted
```

```text
Total Contact: 2624
Summary:
- Phones shared by 2+ contacts: 206
- Contacts involved: 152
- Same name, different order: proposed merge (ask keep-name)
- Same properties: proposed merge the contact person
- Different names sharing at least one phone: listed — ask user action let user make choice
- Always do this action: no merge/delete until user confirms
- No contacts deleted (report only)
```

```text
Total Contact: 2543 → 2543
Summary:
- Improved meaningful names (spaces / Chinese Option1 / English brand reorder)
- Burmese roles kept (spacing only where needed)
- Unsure names listed for user confirm — not edited
- Photos unchanged; no contacts deleted
```

If a delete would happen, report first and wait:

```text
Total Contact: 2624 (current)
Proposed delete: 564 contacts (names with parentheses filter)
Examples: …
Confirm before deleting? (yes/no)
```

## Implementation notes

- Parse vCards by `BEGIN:VCARD` / `END:VCARD`; never drop a card during cleanup.
- When splitting `N`, respect `\;` escapes.
- Fullwidth brackets `（）` and `【】` count as brackets to remove (same as `()`).
- 【】 also to be remove — keep the text inside.
- [] also to be remove — keep the text inside.
- After every action, report Total Contact before/after and summarize changes.
- Never delete contacts silently — Let me know first before deleting any contact.
- Duplicate phone-number check is report-first; merge/delete only after user confirm.
- **Always do this action:** if different contact name but phone number have one of the same number let me know first before merging and deletions. Double check it.
- The same name with Different order whatever chinese english or Brand Name — treat as the same contact name (order-insensitive token compare).
- The same phone number but different contact ask user action let user make choice.
- check contact name of its properties if properties are are the same merge the contact person (TEL/EMAIL/ORG/ADR/URL after phone normalize).
- After uniqueness fixes, verify: phone numbers shared by 2+ contacts = 0.
- if there is photo keep it original do not make any changes (`PHOTO` pass-through).
- when there is duplicate phone number or duplicate contact name, always merging it with the longest contact name of the phone number
- Always ask to which contact name I would prefer to keep (user choice overrides longest-name suggestion).
- rename the contact name if there is need space add space; reorder for meaningful words; if not sure ask me before editing
- Chinese Order Option1; Burmese roles okay; English meaningful brand fix space and reorder list
- English word always Capitalize first letter
- Some Brand name CCTV, MRTV-4 keep All cap letter
- remove (&, $) character
- when need to rename: learn my pattern firstly from contact-naming-pattern.md, then proceed editing
- if there is not sure to naming them let me know first (do not guess)
