# PROJECT_BOUNDARY.md
### Alter Decision Protocol — Open-source / Private / Commercial Boundary

Version: V1.0  
Status: Public-safe

---

## Three-layer structure

```
┌─────────────────────────────────────────────┐
│           AlterAction.ai (commercial)         │
│  hosted demo · UX · future monetization · UI  │
│  ← Not in this repo, not open-source          │
└─────────────────────────────────────────────┘
         ↓ uses / builds on
┌─────────────────────────────────────────────┐
│   Alter Decision Protocol (open protocol)     │
│  prompt · runtime spec · tests · adapters     │
│  ← This repo, MIT open-source                 │
└─────────────────────────────────────────────┘
         ↑ private extension (not committed)
┌─────────────────────────────────────────────┐
│       Private Decision Engine (private)       │
│  personal priorities · private context · profile │
│  ← Not in this repo, never appears            │
└─────────────────────────────────────────────┘
```

---

## Boundary comparison table

| Content type | Open-source? | Notes |
|---|---|---|
| Entry Router logic | ✅ | Entry-mode classification rules |
| Runtime State Contract | ✅ | active_topic / session_facts / must_include, etc. |
| Output Contract | ✅ | situation / tension / counterargument / decision / action |
| Action Compilation format | ✅ | action/target/tool/time/done/fallback |
| Golden Tests (public version) | ✅ | No personal information |
| Platform Adapter | ✅ | GPT / Gemini / Claude / other platforms |
| Example dialogues (anonymous) | ✅ | Use placeholders |
| Private System Instructions | ❌ | Contains personal priorities, not open-source |
| Personal feed / spreadsheet | ❌ | Private information, not committed |
| Real names / contacts | ❌ | Never enters the public repo |
| Visa / residence / finances / health | ❌ | Never enters the public repo |
| Private coaching records | ❌ | Never enters the public repo |
| Job pipeline / application records | ❌ | Never enters the public repo |
| Commercial product source (AlterAction.ai) | ❌ | Separate commercial product, not open-source |
| Backend API / Stripe / Sentry config | ❌ | Commercial product layer, not open-source |

---

## Public-safe content migration rules

When you need to migrate private usage experience into public docs, follow these rules:

### Allowed placeholders

| Private content | Public placeholder |
|---|---|
| Real person's name | user, Contact A, Contact B |
| Real city | City A, City B |
| Real school | Project A, Institution A |
| Real company | current project, external opportunity |
| Real date | date D1, date D2 |
| Real amount | resource constraint, budget ceiling |
| Real visa category | status constraint, legal constraint |

### Procedure

1. Copy the private content into a local temporary document
2. Replace all private identifiers with placeholders
3. Check: can a specific person, place, or institution still be inferred?
4. Only after confirming it can't be reverse-engineered, commit to the public repo
5. Delete the temporary document

---

## Private Decision Engine file list (never open-source)

The following file types **must never appear in this repo**:

```
Derrick_*
*_PRIVATE_FULL*
*_Career_Safe_Audit*
*_Personal_OS*
*ChatContext*
*coaching*
*health*
*immigration*
*strawberry*
*test_results_personal*
Any file containing real names
```

---

## Open-source vs. private feature comparison

| Feature | Open-source (this repo) | Private (not open-source) |
|---|---|---|
| Entry Mode Router | ✅ Fully open-source | ✅ Plus personal priority extensions |
| Runtime Lock | ✅ Fully open-source | ✅ Plus personal session_facts |
| Output Contract | ✅ Fully open-source | ✅ Plus personal action stack |
| Golden Tests | ✅ 10 anonymous tests | ✅ More personal tests |
| Priority stack (P0/P1/P2) | ✅ Generic structure open-source | ❌ Personal priorities not open-source |
| Personal context files | ❌ Not open-source | ✅ Private use |
| Project boundary rules (generic) | ✅ Open-source | ✅ Plus private project boundaries |

---

## Maintenance principles

This boundary doc should be updated when:

1. A new open-source module is added
2. Private content is found to have leaked into the public repo
3. Responsibilities shift between the commercial product layer and the open protocol layer
4. A new platform adapter requires a clearer boundary

**Do not merge the two layers for "convenience" or to avoid the effort of separating them.**
