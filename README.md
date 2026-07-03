# 🐦 Twitter Homepage Clone
### Built by Sibusiso Malokotsa

A pixel-accurate clone of the Twitter (X) Homepage, built using only **HTML and CSS** — no JavaScript, no frameworks, no libraries. Every interactive element on the page works through pure CSS selector logic.

---

## 📸 Preview

> Open `index.html` in any modern browser to view the project.  
> Works on mobile, tablet, laptop, and 4K screens.

---

## 📁 Project Structure

```
twitter-clone/
│
├── index.html          # All page structure and markup
├── style.css           # All styling, layout, and interactions
│
└── assets/
    ├── profile.png     # Sibusiso Malokotsa (logged-in user)
    ├── relebogile.png  # Relebogile Mafere
    ├── zenande.png     # Zenande Liwela
    ├── clen.png        # Clen Letsoenyo
    ├── vusi.png        # Vusi Mvulani
    ├── kamvelihle.png  # Kamvelihle Bafana
    └── moratehi.png    # Moratehi Ntsoele
```

> ⚠️ All image files must remain inside the `assets/` folder for the page to display correctly.

---

## ✅ Features Checklist

### Base Project

| Feature | Status |
|---|---|
| Twitter logo in sidebar | ✅ |
| Navigation items with icons (Home, Explore, Notifications, Messages, Bookmarks, Lists, Profile, More) | ✅ |
| Hover effect on each nav item | ✅ |
| Tweet button in sidebar | ✅ |
| Profile-actions at the foot of the sidebar | ✅ |
| Sidebar styled to match Twitter — fixed, not scrollable, 100vh | ✅ |
| Sticky "Home" header with sparkle icon | ✅ |
| For you / Following tab switcher | ✅ |
| Compose / post-tweet section (avatar, textarea, toolbar icons, Tweet button) | ✅ |
| "Show 1 Tweet" banner | ✅ |
| Styled tweet cards (avatar, name, handle, time, text, action bar) | ✅ |
| Hover effect on tweet cards | ✅ |
| Main feed scrollable while sidebar stays fixed | ✅ |
| Right sidebar: Search bar | ✅ |
| Right sidebar: Trends for you | ✅ |
| Right sidebar: Who to follow | ✅ |
| Responsive layout (mobile, tablet, desktop, 4K) | ✅ |

---

## ⭐ Custom Features

### Feature 1 — CSS-Only Tab Switcher
**Built without Cursor (no AI assistance)**

The **For you / Following** tab switcher works with zero JavaScript.

**How it works:**
- Two hidden `<input type="radio">` elements sit in the HTML before the layout
- Each tab is a `<label>` element linked to one of those radio inputs
- When a radio input is `:checked`, the CSS general sibling combinator (`~`) reaches into the main column and applies `font-weight: 700` and a blue `::after` underline bar to the matching tab label
- Clicking the other tab simply checks the other radio, shifting the active styles instantly

```css
/* The selector that makes it work */
#tab-fy:checked ~ .main .tab-label[for="tab-fy"]::after {
  content: '';
  position: absolute;
  bottom: 0;
  width: 56px;
  height: 4px;
  background: #1d9bf0;
  border-radius: 9999px;
}
```

---

### Feature 2 — CSS-Only Like & Retweet Toggles
**Built with Cursor (AI-assisted)**

Every tweet card has working **Like**, **Retweet**, and **Bookmark** buttons — no JavaScript.

**How it works:**
- Each action button pair is a hidden `<input type="checkbox">` followed immediately by a `<label>` styled as the icon button
- The CSS adjacent sibling selector (`:checked + label`) applies active colours when the checkbox is ticked
- Clicking the label toggles the checkbox, which toggles the styles
- Like turns pink, Retweet turns green, Bookmark turns blue — and clicking again reverses all of it

```css
/* Like active state */
.like-cb:checked + .act-btn.like      { color: #f91880; }
.like-cb:checked + .act-btn.like svg  { fill: #f91880; }

/* Retweet active state */
.rt-cb:checked + .act-btn.rt          { color: #00ba7c; }
```

---

### Feature 3 — CSS-Only Follow / Unfollow Toggle
**Built with Cursor (AI-assisted)**

The **Who to Follow** widget has fully working Follow/Following toggle buttons — no JavaScript.

**How it works:**
- Each person in the widget has a hidden `<input type="checkbox">` before their follow row
- The CSS `:checked ~ .follow-row .follow-label` selector fills the button when followed
- The text "Follow" becomes "Following" using a CSS `::after` pseudo-element — the word "ing" is never typed in the HTML
- Hovering a followed account turns the button red, hinting at unfollow

```css
/* Append "ing" to make "Follow" read "Following" */
.follow-cb:checked ~ .follow-row .follow-label::after {
  content: 'ing';
}

/* Red unfollow hint on hover */
.follow-cb:checked ~ .follow-row:hover .follow-label {
  background: var(--red-lt);
  border-color: var(--red);
  color: var(--red);
}
```

---

## 👥 Tweet Authors

| Name | Topic | Handle |
|---|---|---|
| Relebogile Mafere | Choral Music 🎶 | @relebogile_m |
| Zenande Liwela | Labour Law / Attorney ⚖️ | @zenande_atty |
| Clen Letsoenyo | Data Science & Coding 💻 | @clen_dev |
| Vusi Mvulani | Cell Phone Repairs 📱 | @vusi_fixphones |
| Kamvelihle Bafana | SA Defence Force 🇿🇦 | @kamvelihle_sadf |
| Moratehi Ntsoele | Shakespeare 📖 | @moratehi_lit |

---

## 🛠️ Tech Stack

| Technology | Usage |
|---|---|
| HTML5 | Page structure and semantic markup |
| CSS3 | All styling, layout, theming, and interactions |
| Google Fonts (Inter) | Typography — loaded via CDN |
| SVG Icons | All icons drawn inline — no icon library needed |

**No JavaScript. No frameworks. No libraries.**

---

## 📐 Responsive Breakpoints

| Screen Width | Layout Behaviour |
|---|---|
| `> 1800px` | Wider sidebar (320px) and wider widget panel (400px) |
| `1200px – 1800px` | Standard three-column layout |
| `700px – 1200px` | Right widget panel hidden, two-column layout |
| `< 700px` | Sidebar collapses to icon-only (68px), single-column feed |

---

## 🚀 How to Run

1. Download or clone the project folder
2. Make sure all images are inside the `assets/` folder
3. Open `index.html` in any modern browser (Chrome, Firefox, Edge, Safari)
4. No build step, no terminal, no installs required

```bash
# Optional: serve with VS Code Live Server
# Right-click index.html → Open with Live Server
```

---

## 💡 Key CSS Concepts Used

- **CSS Custom Properties** (variables) for consistent theming
- **Flexbox** for all layout — sidebar, feed, tweet cards, action bars
- **Position: sticky** for the sidebar and header
- **:checked sibling selectors** (`~` and `+`) for all toggle interactions
- **::after pseudo-elements** for the tab underline and "ing" text
- **backdrop-filter: blur()** for the frosted-glass sticky header
- **Media queries** for full responsiveness across all screen sizes
- **SVG inline icons** for crisp rendering at any resolution

---

## 👨🏾‍💻 Author

**Sibusiso Malokotsa**  
[@sibusiso_m](https://twitter.com/sibusiso_m)  
Zaio Bootcamp — Project Simulation: Solo Twitter Project

---

*© 2025 Sibusiso Malokotsa. Built for educational purposes as part of the Zaio Full Stack Development course.*