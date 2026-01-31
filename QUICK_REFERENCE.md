# Quick Customization Reference

## 🎨 Change Colors (countdown.html)

Find this section in the `<style>` tag:

```css
:root {
    --bg-gradient-1: #0a0e27;      /* Background color 1 */
    --bg-gradient-2: #1a1f3a;      /* Background color 2 */
    --accent-color: #00d9ff;        /* Main accent color */
    --accent-glow: rgba(0, 217, 255, 0.4); /* Glow effect */
    --text-primary: #ffffff;        /* Main text */
    --text-secondary: #a0aec0;      /* Labels */
}
```

**Popular Color Combos:**
| Theme | Accent Color | Background 1 | Background 2 |
|-------|-------------|--------------|--------------|
| Ocean Blue | `#00d9ff` | `#0a0e27` | `#1a1f3a` |
| Sunset | `#ff6b35` | `#1a1423` | `#2e1f3a` |
| Forest | `#10b981` | `#0a1f1a` | `#1a2f2a` |
| Purple | `#a855f7` | `#1a0a27` | `#2a1a3a` |
| Neon Pink | `#ff007f` | `#1a0a1a` | `#2a1a2a` |
| Gold | `#fbbf24` | `#1a1a0a` | `#2a2a1a` |

## 📝 Change Text

```css
--main-title: "YOUR GOAL COUNTDOWN";
--subtitle: "Every second counts. Stay focused.";
```

**Example Motivational Messages:**
- "EXAM COUNTDOWN" / "Success is near. Keep studying."
- "WEDDING DAY" / "Love is just around the corner."
- "PROJECT DEADLINE" / "Focus. Execute. Deliver."
- "FITNESS GOAL" / "Your body. Your transformation."
- "VACATION TIME" / "Adventure awaits. Stay patient."

## 📅 Change Target Date

Find this line in the `<script>` section:

```javascript
const TARGET_DATE = new Date(2026, 6, 31, 23, 59, 59);
```

**Date Format:** `new Date(YEAR, MONTH-1, DAY, HOUR, MINUTE, SECOND)`

**Important:** Months are 0-indexed!
- January = 0
- February = 1
- ...
- July = 6
- December = 11

**Examples:**
```javascript
// New Year 2027
const TARGET_DATE = new Date(2027, 0, 1, 0, 0, 0);

// Your birthday June 15, 2026
const TARGET_DATE = new Date(2026, 5, 15, 0, 0, 0);

// Project deadline Oct 20, 2026 5:00 PM
const TARGET_DATE = new Date(2026, 9, 20, 17, 0, 0);
```

## 🔧 KWGT Formula Reference

### Days Remaining
```
$df(yyyy, 7, 31, 2026) - df(D)$
```

### Hours, Minutes, Seconds
```
$df(H, yyyy, 7, 31, 2026, 23, 59, 59)$
$df(m, yyyy, 7, 31, 2026, 23, 59, 59)$
$df(s, yyyy, 7, 31, 2026, 23, 59, 59)$
```

### Full Countdown Display
```
$df(yyyy, 7, 31, 2026) - df(D)$d : $df(H, yyyy, 7, 31, 2026, 23, 59, 59)$h : $df(m, yyyy, 7, 31, 2026, 23, 59, 59)$m
```

### Progress Percentage
```
$100 - (((df(yyyy, 7, 31, 2026) - df(D)) * 100) / 180)$%
```

**Change "180" to your total number of days**

## 🎯 One-Line Changes Cheat Sheet

| What to Change | File | Line to Find | What to Edit |
|----------------|------|--------------|--------------|
| Accent Color | countdown.html | `--accent-color:` | Hex color code |
| Title | countdown.html | `--main-title:` | Your text in quotes |
| Subtitle | countdown.html | `--subtitle:` | Your text in quotes |
| Target Date | countdown.html | `TARGET_DATE = new Date(` | Year, month, day |
| App Name | manifest.json | `"name":` | Your app name |

## 💾 Hosting Cheat Sheet

**GitHub Pages:**
1. github.com → New repository
2. Upload 3 files
3. Settings → Pages → Deploy from main
4. URL: `yourusername.github.io/repo-name/countdown.html`

**Netlify Drop:**
1. app.netlify.com/drop
2. Drag 3 files
3. Instant URL

**Local Test:**
```bash
python -m http.server 8000
# Visit: localhost:8000/countdown.html
```

## 📱 Install Cheat Sheet

**Android (Chrome):**
1. Visit URL
2. Tap "Install app" popup or ⋮ menu → Install app

**iPhone (Safari only):**
1. Visit URL
2. Share button → Add to Home Screen

## 🔍 Troubleshooting Quick Fixes

| Problem | Solution |
|---------|----------|
| No install button | Use HTTPS (GitHub/Netlify) |
| Offline doesn't work | Visit once online first |
| Wrong countdown | Check month (0-indexed!) |
| Colors don't change | Clear cache (Ctrl+Shift+R) |
| KWGT shows null | Check date formula syntax |

---

**Remember:** All files work together. Keep them in the same folder!
