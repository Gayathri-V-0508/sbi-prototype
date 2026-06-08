# 🏦 SBI Digital Banking — Interactive UX/UI Prototype

> **UX/UI Redesign Case Study** | State Bank of India Digital Banking Portal  
> *Transforming India's largest bank into a modern, accessible digital experience*

---

## 🎯 Live Prototype

Open `index.html` in any browser — **no build tools, no dependencies, no server required.**

Or host instantly via GitHub Pages:
1. Push to GitHub → Settings → Pages → Deploy from `main` branch → root `/`
2. Your prototype will be live at `https://yourusername.github.io/sbi-prototype/`

---

## 📋 Project Overview

| Detail | Info |
|--------|------|
| **Designer** | Yakash |
| **Role** | Solo UX/UI Designer |
| **Duration** | 8 Weeks |
| **Domain** | Banking / FinTech |
| **Type** | Web + Mobile Responsive |
| **Year** | 2024 |
| **Institution** | First Year Computer Science Student, Chennai |

---

## 🖥 Screens & Navigation Flows

This prototype includes **10 fully clickable screens** simulating real app interactions:

| Screen | Description |
|--------|-------------|
| 🔐 **Login** | Secure sign-in with biometric option |
| 🏠 **Dashboard** | Balance overview, quick actions, spending preview |
| 💸 **Transfer Step 1** | Select beneficiary with avatar cards |
| 💸 **Transfer Step 2** | Enter amount with smart defaults |
| 📋 **Transfer Step 3** | Review with full transaction summary |
| 🔐 **Transfer Step 4** | OTP / biometric authentication |
| ✅ **Success** | Animated confirmation with receipt |
| 📂 **Transactions** | Full history with date grouping |
| 📊 **Analytics** | Spending by category with visual charts |
| 👤 **Profile** | Account management & settings |
| 📋 **Case Study** | Full UX research documentation |

---

## ✨ Key Features Implemented

### Interactions & Animations
- Screen-to-screen transitions (slide-in / slide-back)
- Animated progress steps (4-step transfer wizard)
- Pulsing success animation with ring effect
- Animated spending bar charts
- Toast notification system
- Active/selected states on beneficiary cards
- Loading simulation for transfer processing

### Design System
- **Colors**: Deep Navy `#0F172A`, Royal Blue `#2563EB`, Emerald `#10B981`
- **Typography**: Poppins (display) + DM Sans (body) + JetBrains Mono (numbers)
- **Spacing**: 8px base grid system
- **Components**: Cards, badges, buttons, inputs, bottom nav, progress steps

### Accessibility
- WCAG 2.1 AA compliant contrast ratios
- 48px minimum touch targets on all interactive elements
- Keyboard-navigable inputs
- Screen reader-friendly semantic HTML
- Visible focus states

---

## 📐 Design Decisions

### Problem Statement
> *"SBI's digital banking portal fails to serve India's most diverse banking population through an interface that creates confusion, erodes trust, and actively discourages digital adoption."*

### Key Improvements

| Issue | Before | After |
|-------|--------|-------|
| Fund Transfer Steps | 12 screens | 5 screens |
| Homepage Elements | 50+ items | 12 items |
| Navigation Depth | 6 levels | 2 levels max |
| Touch Targets | 24px avg | 48px min |
| Typography | 11px Times NR | 16px DM Sans |
| Color Contrast | 2.8:1 (fails) | 7:1 (exceeds WCAG AA) |

### Target Impact Metrics

| Metric | Before | After Target |
|--------|--------|------|
| Task Completion Rate | 61% | 88% |
| Average Transfer Time | 8.2 min | 3.1 min |
| Mobile Session Abandonment | 52% | 22% |
| Net Promoter Score | 18 | 48 |
| Accessibility Score | 32/100 | 94/100 |

---

## 🧭 User Personas

**1. Riya Sharma (Urban Professional, 26)**  
Wants 30-second fund transfers, spending analytics, FD + SIP management in one place.

**2. Meera Krishnan (SME Owner, 36)**  
Needs bulk vendor payments, GST statement downloads, no session timeouts during batch operations.

**3. Arjun Patel (Engineering Student, 20)**  
Needs guided education loan application, step-by-step flows, first-time digital banking support.

---

## 🔬 UX Research Methods Used

- **Heuristic Evaluation** — Nielsen's 10 Usability Heuristics applied to current SBI portal
- **Competitor Analysis** — HDFC NetBanking, ICICI iMobile, Paytm Payments Bank
- **User Persona Development** — 10 representative user profiles
- **User Flow Mapping** — Fund transfer journey optimized from 12 → 5 steps
- **Accessibility Audit** — WCAG 2.1 AA compliance strategy
- **Before vs After Comparison** — 15 key UX dimensions measured

---

## 📁 File Structure

```
sbi-prototype/
├── index.html          ← Complete prototype (single file, zero dependencies)
└── README.md           ← This file
```

> The entire prototype is a single self-contained HTML file with all CSS and JavaScript inline.  
> No npm, no webpack, no frameworks — just open and click.

---

## 🚀 Deploy to GitHub Pages

```bash
# 1. Create a new repo on GitHub named 'sbi-prototype'

# 2. Initialize and push
git init
git add .
git commit -m "feat: SBI Banking UX redesign prototype"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/sbi-prototype.git
git push -u origin main

# 3. Enable Pages
# GitHub → Repo Settings → Pages → Source: Deploy from branch → main → / (root) → Save
```

Your prototype will be live in ~60 seconds at:  
`https://YOUR_USERNAME.github.io/sbi-prototype/`

---

## 🛠 Tech Stack

| Technology | Usage |
|------------|-------|
| HTML5 | Semantic structure |
| CSS3 | Custom properties, Grid, Flexbox, animations |
| Vanilla JavaScript | Screen navigation, state management |
| Google Fonts | Poppins, DM Sans, JetBrains Mono |
| SVG | Donut chart visualization |

---

## 📚 Case Study Highlights

This prototype includes a built-in **interactive case study screen** accessible from the Profile tab, covering:
- Design impact metrics
- Before vs After comparisons
- Heuristic evaluation findings
- User persona profiles
- Color palette and design system
- Key learnings

---

## 👤 About

**Yakash** — First Year Computer Science Student, Chennai, India  
Portfolio project demonstrating UX research, interaction design, and front-end prototyping skills.

*This is a student portfolio project. SBI branding is used for educational/portfolio purposes only.*

---

⭐ If this helped you, consider giving the repo a star!

