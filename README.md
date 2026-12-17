# Financial Domain Case Studies

A curated collection of presentation-ready case studies covering key investment banking and financial operations domains—**Corporate Actions**, **KYC / AML**, and **Reconciliation**.

## Repository Structure

```text
.
├── Corporate Action/
│   └── Bonus Issue - Reliance Industries Case Study.pptx
├── KYC/
│   └── NatWest AML_KYC Lapse Case Study.pptx
├── Reconciliation/
│   └── Wirecard Fraud Case Study.pptx
├── .gitattributes
├── .gitignore
├── CHANGELOG.md
└── README.md
```

> **Note:** Local speaker notes are intentionally excluded from version control via `.gitignore`.

## Case Studies Index

| Domain | Case Study | File |
| --- | --- | --- |
| Corporate Action | Bonus Issue — Reliance Industries | [Bonus Issue - Reliance Industries Case Study.pptx](Corporate%20Action/Bonus%20Issue%20-%20Reliance%20Industries%20Case%20Study.pptx) |
| KYC / AML | NatWest AML/KYC Lapse | [NatWest AML_KYC Lapse Case Study.pptx](KYC/NatWest%20AML_KYC%20Lapse%20Case%20Study.pptx) |
| Reconciliation | Wirecard Fraud | [Wirecard Fraud Case Study.pptx](Reconciliation/Wirecard%20Fraud%20Case%20Study.pptx) |

## How to Use

GitHub cannot render `.pptx` slides inline in full fidelity. To view any presentation:

1. Click the file link above (or browse to the folder).
2. Select **Download raw file** (or the download icon) to open it locally in Microsoft PowerPoint, LibreOffice Impress, or Google Slides.

## Maintaining This Repository

### Adding a New Case Study

1. Place the `.pptx` file inside the matching domain folder (or create a new top-level domain folder if needed).
2. Update the **Case Studies Index** table and **Repository Structure** in this `README.md`.
3. Log the addition in `CHANGELOG.md`.
4. Stage, commit, and push your changes:

```bash
git status
git add .
git commit -m "Add <Domain>: <Case Study Name>"
git push
```

### Updating an Existing Presentation

1. Save the updated `.pptx` over the existing file (keep the filename consistent to preserve links).
2. Run:

```bash
git add "<Folder>/<Filename>.pptx" CHANGELOG.md
git commit -m "Update <Case Study Name>: <brief note on changes>"
git push
```

### Quick Git Safety Check

Before committing, run `git status` to verify that temporary PowerPoint lock files (`~$*.pptx`) and local speaker notes are not staged.
