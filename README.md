# 📖 Bible Versions JSON Dataset

A free, open-source collection of **35 English Bible versions** and **38 total languages** in **JSON format**, structured by book, chapter, and verse. Some versions include the **Full Bible**, while others are **New Testament only**.
This is the **most comprehensive JSON dataset of English Bible translations** available, including popular versions like **NLT, NIV, NKJV, NASB, ESV, KJV, and more**.
Each translation is stored as its own `.json` file for easy parsing, analysis, app development, or AI projects.

## 🗂️ Structure

Each file represents a single Bible version (e.g., `niv.json`, `kjv.json`, `esv.json`).  
Verses are stored in a consistent JSON structure:

```json
{
  "Genesis": {
    "1": {
      "1": "In the beginning God created the heavens and the earth.",
      "2": "Now the earth was formless and empty..."
    },
    "2": { ... }
  },
  "Exodus": { ... }
}
```

This structure makes it easy to:

- Iterate through chapters or verses
- Build Bible search tools
- Compare translations
- Feed data into apps, websites, or AI/NLP models


- ✅ Top-level keys = Book names
- ✅ Second-level keys = Chapter numbers
- ✅ Third-level keys = Verse numbers

## 🧠 Use Cases

- Bible apps and APIs
- AI and NLP text analysis
- Theological research
- Cross-version comparison tools
- Verse similarity or embedding models
- Scripture memorization apps

## 📜 About Non-Canonical / Deuterocanonical Books

This dataset includes access to books often referred to as the "Apocrypha" or "Deuterocanonical" books. While not included in the standard Protestant canon of 66 books, they hold significant historical, theological, and literary value.

### Why are they important?
These texts bridge the historical gap (often called the "Intertestamental Period") between the Old and New Testaments. They provide crucial context for understanding the cultural and political landscape of Judea leading up to the time of Jesus, particularly the struggles against Hellenism and the origins of Jewish festivals like Hanukkah.

### Who follows them?
* **Catholic & Orthodox Traditions:** Recognize most of these books as **Deuterocanonical** ("second canon"), meaning they are considered inspired scripture and are used to establish doctrine.
* **Anglican & Lutheran Traditions:** Often view these books as useful for instruction and "examples of life and instruction of manners," though generally not used to establish doctrine.
* **Coptic Tradition:** Includes books like the Prayer of Manasseh in their canonical lists.

### How were they found?
Most of these books were preserved through the **Septuagint (LXX)**, the Greek translation of the Old Testament widely used by early Christians and the writers of the New Testament. In modern times, the discovery of the **Dead Sea Scrolls** at Qumran provided significant archaeological evidence, containing Hebrew and Aramaic fragments of books like Tobit and Sirach, confirming their ancient usage and circulation alongside canonical texts.

### Included Books
The following books are available in relevant versions within this dataset:

* **Tobit**
* **Judith**
* **Wisdom of Solomon**
* **Sirach (Ecclesiasticus)**
* **Baruch (including the Epistle of Jeremiah)**
* **First Maccabees**
* **Second Maccabees**
* **Prayer of Manasseh** (Found in Coptic canons; sometimes appended to Chronicles)

## 🛠️ Contributing

Pull requests are welcome! If you’d like to:

- Add new versions
- Fix formatting or verse issues
- Improve data consistency

…please open a PR or issue.

If you're feeling generous and want to see this get completed, consider supporting me below ↓

<a href="https://www.buymeacoffee.com/arrontaylor" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me A Coffee" style="height: 60px !important;width: 217px !important;" ></a>

## ❤️ Acknowledgments

Data was collected and structured to make Scripture easier to study, compare, and use in digital projects.
Special thanks to open Bible resources and the developer community for keeping these texts accessible.

<!-- BOT_CLI_HELPERS_START -->
## Multi-Repo Bot CLI Helpers

All helpers accept a short repository name (such as `tcm_basics`), a full `owner/repo` path, or no repository argument to default to `carmelsinaitabor/bible_dailydevotional`:

- **Check runs and open issues (`checkpipeline`):**
  - `checkpipeline tcm_basics` — lists recent workflow runs and open issues on `carmelsinaitabor/tcm_basics`
  - `checkpipeline carmelsinaitabor/temp_dump` — accepts full `owner/repo` syntax
  - `checkpipeline` — defaults to `carmelsinaitabor/bible_dailydevotional`
- **Assign a task or trigger Chief (`askchief`):**
  - `askchief tcm_basics "Audit index layout and check broken links"` — opens a `[Chief]` issue on `carmelsinaitabor/tcm_basics`
  - `askchief "Audit daily pipeline logs"` — opens a `[Chief]` issue on `carmelsinaitabor/bible_dailydevotional`
  - `askchief tcm_basics` — triggers `chief.yml` (or falls back to `bot_chief.yml`) directly without opening a new issue
- **Full daily status report (`dailyreport`):**
  - `dailyreport tcm_basics` — displays the latest 10 workflow runs, open issues, and open PRs on `carmelsinaitabor/tcm_basics`
  - `dailyreport` — defaults to `carmelsinaitabor/bible_dailydevotional`
- **Close specific issues (`closeissue`):**
  - `closeissue tcm_basics 1` — closes issue `#1` on `carmelsinaitabor/tcm_basics` (supports multiple issue numbers, e.g. `closeissue tcm_basics 1 2`)
  - `closeissue 12` — closes issue `#12` on `carmelsinaitabor/bible_dailydevotional`
- **Batch-close `bot-triage` issues (`closeissues`):**
  - `closeissues tcm_basics` — closes all open issues labeled `bot-triage` on `carmelsinaitabor/tcm_basics`
  - `closeissues` — batch-closes open `bot-triage` issues on `carmelsinaitabor/bible_dailydevotional`
- **Check scheduled workflows and next-day queue (`tomorrowcheck`):**
  - `tomorrowcheck tcm_basics` — lists active workflows and recent `schedule` runs on `carmelsinaitabor/tcm_basics`
  - `tomorrowcheck` — checks scheduled runs and displays the tail of `source_devotionals.txt` on `carmelsinaitabor/bible_dailydevotional`
  - `checkdevo` — Check the latest scheduled Daily Devotional run and step status
  - `addmusic` — Custom Cloud Shell CLI helper
  - `adhoc` — Custom Cloud Shell CLI helper
  - `checkchief` — Custom Cloud Shell CLI helper
  - `checkrun` — Custom Cloud Shell CLI helper
  - `checkwhatsapp` — Custom Cloud Shell CLI helper
  - `checkworkflow` — Custom Cloud Shell CLI helper
  - `csclean` — Custom Cloud Shell CLI helper
  - `cslist` — Custom Cloud Shell CLI helper
  - `csnuke` — Custom Cloud Shell CLI helper
  - `csstop` — Custom Cloud Shell CLI helper
  - `devo2` — Custom Cloud Shell CLI helper
  - `devopull` — Custom Cloud Shell CLI helper
  - `mixmusic` — Custom Cloud Shell CLI helper
  - `mp3list` — Custom Cloud Shell CLI helper
  - `readme` — Custom Cloud Shell CLI helper
  - `synctelegram` — Sync telegram_alert.yml and Telegram secrets across all repositories
  - `checktelegram` — Check recent runs and latest log of telegram_poller.yml in bot-hub
  - `wkissue` — Custom Cloud Shell CLI helper
  - `wkprev` — Custom Cloud Shell CLI helper
  - `wkstage` — Custom Cloud Shell CLI helper
  - `wkstatus` — Custom Cloud Shell CLI helper
  - `ls` — Cloud Shell helper command `ls`
  - `grep` — Cloud Shell helper command `grep`
  - `fgrep` — Cloud Shell helper command `fgrep`
  - `egrep` — Cloud Shell helper command `egrep`
  - `ll` — Cloud Shell helper command `ll`
  - `la` — Cloud Shell helper command `la`
  - `l` — Cloud Shell helper command `l`
  - `alert` — Cloud Shell helper command `alert`
  - `_devo_gh_token` — Cloud Shell helper command `_devo_gh_token`
  - `_resolve_carmel_repo` — Cloud Shell helper command `_resolve_carmel_repo`
<!-- BOT_CLI_HELPERS_END -->

## Carmel Bot Alerts (`/chief` via Telegram)

- **Assign a task to Chief:** Send `/chief <repo> <task>` in **Carmel Bot Alerts** (for example, `/chief bible_dailydevotional Check cover rotation warning`). Multi-line messages work too—line 1 becomes the issue title and subsequent lines become the issue body.
- **List commands & repos:** Send `/chief help`.
- **Timing & security:** GitHub Actions (`bot-hub/telegram_poller.yml`) polls Telegram automatically (typically every 5–15 minutes depending on GitHub's queue), ignores messages from any chat other than `TELEGRAM_CHAT_ID`, and replies with the created GitHub Issue link.
