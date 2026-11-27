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
