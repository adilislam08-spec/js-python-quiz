# JS aur Python Forms Quiz 🚀

JavaScript forms aur Python/Django backend forms ki practice ke liye ek chhota sa online quiz — modern 3D look ke saath. Koi library ya dependency nahi, sirf ek `index.html` file hai.

## Features

- **3 tracks** — 🟨 JavaScript Forms, 🐍 Python / Django Forms, ⚡ Mixed Challenge
- **30 sawalon ka bank** (15 JS + 15 Python), har run mein random **10 sawal**
- Options bhi shuffle hote hain, sahi jawab har baar alag jagah aata hai
- **Turant feedback** — sahi/galat highlight aur Hinglish mein explanation
- Live **score aur 🔥 streak**, progress bar
- Result screen par score ring, JS/Python breakdown, best streak
- **Galat sawalon ki review** aur unhi ko dobara practice karne ka button
- Best score aur history browser ke `localStorage` mein save rehta hai

## Topics covered

**JavaScript Forms:** `preventDefault()`, `.value`, submit/input/change events, HTML5 validation (`required`, `type="email"`, `pattern`), `FormData`, checkbox/radio/select handling, `disabled` vs `readonly`, `checkValidity()`, label `for`/`id`.

**Python / Django Forms:** `ModelForm`, `is_valid()`, `cleaned_data`, `{% csrf_token %}`, `request.POST`, `save(commit=False)`, widgets, `EmailField`, `form.as_p`, `form.errors`, `initial`, GET vs POST, PRG pattern, `clean_<field>()`, `instance=`.

## Kaise chalaye

Bas `index.html` browser mein kholo — koi server ya install nahi chahiye.

```bash
# Ya local server se:
python3 -m http.server 8000
# Phir browser mein http://localhost:8000
```

GitHub Pages par daalna ho to repo Settings → Pages → branch `main` select karo, quiz online live ho jayega.

## Tech

- Pure HTML, CSS (3D transforms, gradients, shadows) aur vanilla JavaScript
- No external dependencies, no build step

Banaya Adil ke liye — forms practice ke liye. 💪
