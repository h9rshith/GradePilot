# GradePilot
# GradePilot

Plan your grades and hit the SGPA you want.
**Exclusively for NGIT and KMEC.** 

GradePilot is a single-page grade planner for Osmania University R24 engineering, Semester 1 (CSE and CSM). Enter your internal marks, set a target SGPA, and see exactly how many external marks you need in each subject.

## Features

- **Target SGPA planner:** set a target with a slider and get the external marks needed per subject. Choose a Balanced, Theory-focused or Lab-focused strategy.
- **Internal marks (CIE):** theory CIE = (Test 1 + Test 2) / 2 + Assignments. Labs take the total CIE awarded.
- **Required marks for every grade:** the external marks needed for each grade (S to E) in every subject. Download it as a PDF after entering your marks.
- **SGPA estimate:** pick the grade you expect in each subject and see the credit-weighted SGPA.
- **CGPA calculator:** add earlier semesters and calculate CGPA as the credit-weighted result.
- **Editable grade bands:** cut-offs default to OU R24 and can be changed in Settings.
- **CSV export, dark and light themes, and automatic saving** of your data in the browser.

## Project structure

```
.
├── render.yaml
└── public/
    └── index.html
```

The whole app is one self-contained HTML file with no build step.

## Run locally

Open `public/index.html` in any modern browser, or serve the folder:

```bash
cd public
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Deploy on Render

1. Push this repo to GitHub or GitLab, with `render.yaml` at the root.
2. In the Render dashboard, choose **New > Blueprint** and select the repo.
3. Render deploys the static site from `./public`.

## Notes

- The PDF export loads jsPDF from cdnjs, so it needs an internet connection.
- Marks are saved in your browser's local storage. Use **Reset all data** in Settings to clear them.
- Grade bands and pass rules follow OU R24. Check your college's rules for exact bands.
- Results are estimates for planning only and are not official.
