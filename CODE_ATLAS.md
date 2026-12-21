# OpenReader · מפת קוד וקטלוג מאגר

<!-- code-atlas-live-sync-20261221 -->
## קטלוג חי לענף הנוכחי (`upstream-sync/OpenReader-20261222`)

- **מאגר:** `davidpovarsky/OpenReader` · **ענף:** `upstream-sync/OpenReader-20261222` · **בסיס מסונכרן:** `fe9f2733c7ad` · **תאריך סנכרון:** `2026-12-21`
- **סה״כ נתיבים במעקב (אחרי ניקיון):** `96` · **תיקיות קוד:** `6`
- **קבצי הקטלוג החי:** [תיקיות מימוש](.github/code-atlas/current/MODULES.md) · [עץ מלא](.github/code-atlas/current/TREE.txt) · [מפתח נתיבים](.github/code-atlas/current/paths.tsv) · [הצהרות קוד](.github/code-atlas/current/symbols.tsv)
- **כללי נקיות וראיות:** [`EVIDENCE_ARCHIVE.md`](EVIDENCE_ARCHIVE.md) · [`.github/workflows/evidence-hygiene-guard.yml`](.github/workflows/evidence-hygiene-guard.yml)

### עץ ברמה העליונה (upstream-sync/OpenReader-20261222)

```text
  .github/  (1)
  .gitignore
  AGENTS.md
  CLAUDE.md
  EVIDENCE_ARCHIVE.md
  LICENSE
  OpenReader/  (79)
  OpenReader.xcodeproj/  (3)
  README.md
  README_CN.md
  UPSTREAM_FORK.md
  docs/  (5)
```

### התפלגות נתיבים (upstream-sync/OpenReader-20261222)

| סוג משוער | כמות | דוגמאות |
|---|---:|---|
| מסכים וממשק | 34 | `OpenReader/ContentView.swift` · `OpenReader/Support/ViewModifiers.swift` |
| משאבים ונכסים | 21 | `.gitignore` · `LICENSE` |
| שירותים וליבה | 19 | `OpenReader/Services/AIStore.swift` · `OpenReader/Services/AnnotationStore.swift` |
| מודלים וחוזים | 9 | `OpenReader/Models/AIModels.swift` · `OpenReader/Models/BibEntry.swift` |
| תיעוד | 6 | `AGENTS.md` · `CLAUDE.md` |
| מימוש | 4 | `OpenReader/OpenReaderApp.swift` · `OpenReader/Support/AppLanguage.swift` |
| בנייה וכלים | 3 | `.github/workflows/evidence-hygiene-guard.yml` · `OpenReader.xcodeproj/xcuserdata/alfie.xcuserdatad/xcschemes/xcschememanagement.plist` |
<!-- /code-atlas-live-sync-20261221 -->

## לפני כתיבה ובדיקות

1. בדקו את הענף ואת השינויים המקומיים (`git status --short --branch` ו־`git rev-parse HEAD`).
2. קראו את `AGENTS.md` / `CLAUDE.md` ואת `EVIDENCE_ARCHIVE.md` לפני הוספת קבצים.
3. שמרו על הפרדת Upstream/Downstream; אל תשמרו ראיות, לוגים או `.xcresult` בתוך המאגר (שמרו תחת `/mnt/development/projects/agent-evidence/OpenReader/` או `.reports/`).
4. ודאו שכל קובץ קוד חדש רשום ב־`Package.swift` / `.xcodeproj` / מניפסט הבנייה המתאים.
