# CGPA Calculator

A mobile-friendly CGPA calculator written in plain HTML, CSS, and JavaScript. No frameworks and no build step. Just open `index.html`.  
[CGPA Calculator](https://eddwsbdi.github.io/cgpa-calculator/)

## Features
- Multiple semesters, each with its own GPA
- Live cumulative CGPA in a progress ring
- Credit-weighted calculation on a 4.0 scale
- Add and remove courses and semesters
- Light and dark themes (follows your device setting)
- Data saved in the browser with `localStorage`
- Responsive layout designed for phones first

## How to Run
Open `index.html` in any modern browser.

## How It Works
CGPA = total (credits × grade points) ÷ total credits, across all semesters.

## Grade Scale
| Grade | Points | Grade | Points |
|-------|--------|-------|--------|
| A+ / A | 4.0 | C+ | 2.3 |
| A- | 3.7 | C | 2.0 |
| B+ | 3.3 | C- | 1.7 |
| B | 3.0 | D | 1.0 |
| B- | 2.7 | F | 0.0 |

## Customize
Edit the `GRADES` object in `index.html` to match your university's scale.

## Project Structure
```
cgpa-calculator/
├── index.html
├── README.md
└── .gitignore
```

## Possible Improvements
- Support a 10-point scale
- Include previous CGPA and credits
- Export results as PDF or an image
- Target CGPA planner
