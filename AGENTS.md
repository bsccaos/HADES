# AGENTS.md

## Agent Instructions & Commit Policy

### ⚠️ Git Commit and Push Directive
- **ALWAYS ask for explicit user confirmation before executing any `git commit` or `git push`**.
- Always perform build and test tasks locally first so the user can review changes locally (`python -m mkdocs build` and `python -m mkdocs serve`).
- Do NOT auto-commit or auto-push changes under any circumstances without first asking and receiving user approval.

---

## 📋 Completed Tasks Log

1. **Repository Setup & Cloning**
   - Cloned remote repository `bsccaos/HADES` locally into `C:\Users\bscuser\Documents\Repos\HADES`.
   - Configured `site_url: https://bsccaos.github.io/HADES/` in [`mkdocs.yml`](file:///C:/Users/bscuser/Documents/Repos/HADES/mkdocs.yml).
   - Created GitHub Actions workflow in [`.github/workflows/publish.yml`](file:///C:/Users/bscuser/Documents/Repos/HADES/.github/workflows/publish.yml).

2. **Homepage Content (`docs/index.md`)**
   - Extracted official BSC HADES description, research directions, lab affiliations, and contact details.

3. **Team Roster Update (`docs/team.md`)**
   - Corrected sister research groups to **SODES** and **AIDES** only.
   - Extracted and populated all **28 team members** across all 3 pages (`page=0`, `page=1`, `page=2`).
   - Added **Senior Staff** section right after Group Leader (Feng Chang, Ivan Rodriguez Ferrandez, Ramon Canal, Juan Carlos Rodriguez Rivas, Matina Maria Trompouki, Sergi Alcaide).

4. **Publications Extraction (`docs/publications.md`)**
   - Extracted **all 298 publications** across all 10 pages (`page=0` to `page=9`) from the official BSC HADES publications repository.
   - Added complete **Authors**, **Venue/Journal names**, paper **Titles**, and direct repository links.
   - Verified clean local compilation via `python -m mkdocs build`.

5. **Hardware IPs Extraction (`docs/ips/index.md`)**
   - Extracted official hardware IP components from `https://bsccaos.github.io/`: **SafeSU**, **SafeTI**, **SafeDE**, **SafeDM**, **SafeLS**, and **SAURIA**.
   - Included full descriptions, DOI links, and GitHub repository references.

6. **Software & Tools Update (`docs/software/index.md`)**
   - Extracted **SafeSoftDR** (Safe Software Diverse Redundancy library) with arXiv DOI link and GitHub repository reference.
   - Added real-time interference accounting and critical GPU/SYCL tooling sections.

7. **Team Roster CSV & ORCID Integration (`docs/team.csv` & `docs/team.md`)**
   - Created a structured CSV dataset [`docs/team.csv`](docs/team.csv) containing all 28 team member names, categories, titles, emails, and ORCID URLs.
   - Rendered [`docs/team.md`](docs/team.md) from the CSV data, displaying a small ORCID logo icon with direct link next to each member's name.

8. **Systems on Chip (SoCs) Pages Setup (`docs/socs/`)**
   - Created dedicated pages for **METASAT** ([`docs/socs/metasat.md`](docs/socs/metasat.md)), **SELENE** ([`docs/socs/selene.md`](docs/socs/selene.md)), and **SafeTSoC** ([`docs/socs/safetsoc.md`](docs/socs/safetsoc.md)) with concise architecture descriptions and public repository links.
   - Updated [`docs/socs/index.md`](docs/socs/index.md) with a bullet list linking directly to each SoC platform page.
   - Configured nested navigation in [`mkdocs.yml`](mkdocs.yml).

9. **SPARROW Hardware IP Documentation (`docs/ips.csv` & `docs/ips/index.md`)**
   - Added **SPARROW** AI SIMD vector accelerator documentation, specifications, public repository links (`metasat-public/metasat-hardware` and `metasat-public/sparrow-tutorial`), and DOIs (`10.23919/DATE54114.2022.9774730`, `10.1145/3577949.3577968`) to [`docs/ips.csv`](docs/ips.csv).
   - Regenerated [`docs/ips/index.md`](docs/ips/index.md) via [`scripts/generate_ips.py`](scripts/generate_ips.py) with automatic BibTeX entries.

---

## 📌 Pending Tasks

1. **Hardware IPs Integration in SoCs**
   - Link the hardware IPs developed (SafeSU, SafeTI, SafeDE, SafeDM, SafeLS, SAURIA, SPARROW) with their specific integrations in each SoC platform (METASAT, SELENE, SafeTSoC).

2. **Document Vortex GPGPU Integration into NOEL-V**
   - Detail the architectural integration of the open-source **Vortex** RISC-V GPGPU into Frontgrade Gaisler's NOEL-V core ecosystem within the MPSoC platforms (e.g., METASAT).

3. **Advanced Architecture Specifications & Diagrams**
   - Add detailed specs and architecture block diagrams for space-grade MPSoCs and safety-critical acceleration platforms.



