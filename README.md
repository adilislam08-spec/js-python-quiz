# JS and Python Forms Quiz

A small quiz app I made to practice JavaScript forms and Python/Django backend forms. It is a single `index.html` file - no library or dependency needed.

## Features

- **3 tracks** - JavaScript Forms, Python / Django Forms, Mixed Challenge
- **30 questions** in the bank (15 JS + 15 Python), random **10 questions** every time
- Options are also shuffled, so the correct answer comes at a different place every time
- **Instant feedback** - correct/wrong highlight with a simple explanation
- Live **score and streak**, progress bar
- Result screen with score, JS/Python breakdown and best streak
- **Review of wrong answers** and a button to retry only those
- Best score and history saved in the browser with `localStorage`

## Topics covered

**JavaScript Forms:** `preventDefault()`, `.value`, submit/input/change events, HTML5 validation (`required`, `type="email"`, `pattern`), `FormData`, checkbox/radio/select handling, `disabled` vs `readonly`, `checkValidity()`, label `for`/`id`.

**Python / Django Forms:** `ModelForm`, `is_valid()`, `cleaned_data`, `{% csrf_token %}`, `request.POST`, `save(commit=False)`, widgets, `EmailField`, `form.as_p`, `form.errors`, `initial`, GET vs POST, PRG pattern, `clean_<field>()`, `instance=`.

## How to run

Just open `index.html` in the browser - no server or install needed.

```bash
# Or with a local server:
python3 -m http.server 8000
# Then open http://localhost:8000 in the browser
```

To put it on GitHub Pages, go to repo Settings -> Pages and select the `main` branch. The quiz will go live online.

## Tech

- Plain HTML, CSS and vanilla JavaScript
- No external dependencies, no build step

Made by Adil Islam
