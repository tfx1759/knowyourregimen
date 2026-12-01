# Know your regimen

Plain-language patient guides to cancer treatment regimens, with one searchable page to find them.

Open `index.html` to search by drug (generic or brand), combination, cancer type, treatment setting, biomarker or clinical trial (for example "Keytruda", "carbo pem", "adjuvant", "EGFR", "KEYNOTE-522"), or browse by cancer type and treatment setting (neoadjuvant, perioperative, adjuvant, chemoradiation, metastatic first line, later line). Each regimen has a two-page guide in two versions, plain and with overall survival data, as a web page and a PDF.

The site is static: it has no server and no build step, so it can be hosted as-is (for example with GitHub Pages from the repository root).

**Status:** draft guides for clinician review. They support, and do not replace, advice from the care team.

## Updating
The guides and this page are generated from content files kept outside this repository. After rebuilding, copy the new site in with:

```
python3 tools/build_site.py
python3 tools/export_site.py /path/to/knowyourregimen
```

## Backups and restore points
Every saved version of the site lives in this repository's history. Two workflows (in the **Actions** tab) make that easy to use:

- **Back up site** runs on the 1st of each month, or whenever you click *Run workflow*. It tags the current site as a restore point named `site-YYYY-MM-DD` (listed under **Code > Tags**) and copies the full history and all restore points to the private repository `tfx1759/knowyourregimen_backup`. The backup repository is storage only and does not publish a website.
- **Restore site** puts the live site back to a restore point. Click *Run workflow*, enter the restore point (for example `site-2026-12-01`) and type `RESTORE`. It adds a new commit on `main`, keeps the current custom domain (`CNAME`), and first saves the site as it was as `site-…-before-restore`, so a restore can be undone the same way. GitHub Pages republishes within a few minutes.

**Setup (once):** the copy to the backup repository needs a token saved as the secret `BACKUP_TOKEN` in this repository (Settings > Secrets and variables > Actions). Create it at GitHub Settings > Developer settings > Fine-grained tokens, with access to `knowyourregimen_backup` only, and set **Contents** and **Workflows** to *Read and write* (Workflows is needed because the backup includes the workflow files). When it expires, create a new one and replace the secret.

**If this repository is lost:** the backup repository holds the full history. Copy it into a new repository and turn on GitHub Pages there (Settings > Pages, branch `main`, folder `/`).

If the backup copy fails because `main`'s history was overwritten, the backup repository still holds the older history and the workflow's failure email is the warning. GitHub pauses scheduled workflows after 60 days with no commits; the Actions tab then shows a button to turn **Back up site** back on.
