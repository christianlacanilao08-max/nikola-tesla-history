# Nikola Tesla History — The Man Who Lit the Modern World

An interactive, self-contained HTML/CSS/JS website that tells the story of **Nikola Tesla (1856–1943)** — the visionary electrical engineer whose alternating-current (AC) system still powers every outlet, screen, and engine on Earth today.

Built with zero dependencies (no bundler, no frameworks), this page combines rich storytelling, a polished dark theme, and hands-on interactivity to make Tesla's life and legacy engaging for students, history buffs, and the curious alike.

---

## 🚀 Features

### Hero & Visuals
- **Animated AC-coil hero** with a subtle grid + pulsing signal dot
- **Headline gradient** highlighting "The Man Who Lit the Future"
- **Stat chips**: ~300 patents, 1891 Tesla coil, and his famed 25¢/hour Edison salary

### Navigation
- **Sticky table-of-contents nav** that follows you as you scroll
- Section links: Early Years, War of Currents, Inventions, Timeline, Legacy, Quiz
- Accessible skip-link and semantic landmarks

### Content Sections
| Section | Highlights |
|---|---|
| **01 · Early Years** | Birth under a lightning storm, childhood visions, Graz challenge, NY arrival with 4¢ |
| **02 · War of Currents** | DC vs. AC showdown, Westinghouse partnership, 1893 White City lighting |
| **03 · Inventions** | AC motor, Tesla coil, wireless power/radio, remote control, fluorescent lighting, induction motor |
| **04 · Timeline** | 10 milestones from 1856 to 1943 |
| **05 · Legacy** | The grid, the SI tesla unit, modern hype, wireless charging |
| **06 · Quiz** | 5 interactive questions with instant feedback and explanations |

### Interactivity
- **5-question quiz** with immediate right/wrong feedback and a final completion state
- **Hover/focus states** on all cards and buttons
- **Fully responsive**: desktop (1000px) and mobile (390px) verified with no horizontal overflow

---

## 🛠 Tech Stack

- **HTML5** — semantic structure, meta description, viewport
- **CSS3** — custom properties, grid, gradients, media queries, mask-image
- **Vanilla JavaScript** — IIFE module, DOM manipulation, event handling

No build tools. No frameworks. Just open `index.html`. Zero dependencies.

---

## 📖 How to Use

1. **Clone or download** this repository.
2. **Open `index.html`** in any modern browser (Chrome, Firefox, Edge, Safari).
3. Scroll through the sections or jump via the sticky nav.
4. Test yourself with the **Tesla quiz** at the bottom.

> Tip: For a local dev feel, run `python3 -m http.server 8000` and visit `http://localhost:8000`.

---

## 🖼 Screenshots

| Desktop Preview |
|---|
| ![Nikola Tesla History — desktop](./screenshots/index-1280x800-20261223-000719.png) |

---

## 🧠 Frequently Asked Questions

**Why is AC better than DC for long distances?**
Because AC can be **stepped up to high voltage**, transmitted with low loss, and **stepped back down** for safe home use — DC in Tesla's day required a generating station every mile or so.

**What did Tesla actually invent?**
His core contributions include the **polyphase AC system**, the **induction motor**, the **Tesla coil**, and foundational **radio/wireless power** patents. The US Supreme Court later upheld his radio primacy over Marconi.

**Was Tesla underpaid by Edison?**
Legend says Edison promised $50,000 for improving his generators and later dismissed it as "an American joke." Tesla's documented salary was about **$25/week** at Edison Machine Works.

**What happened to Wardenclyffe?**
His planned global wireless tower ran out of funding after J.P. Morgan withdrew support; it was dismantled in 1917. The site is now a museum initiative.

**Why is the SI unit called "tesla"?**
The **tesla (T)** measures magnetic flux density, named in 1960 to honor his rotating-magnetic-field discoveries.

---

## 🧭 Exploration Guide

Want to go deeper after the site?

- **Books**: *Tesla: Man Out of Time* by Margaret Cheney; *Wizard: The Life and Times of Nikola Tesla* by Marc Seifer
- **Museums**: Tesla Science Center at Wardenclyffe (NY), Nikola Tesla Museum (Belgrade)
- **Legacy in action**: read about modern wireless charging standards (Qi) and the global HVDC grids that continue Tesla's transmission dream

---

## 📄 License

This is an educational/historical fan project. Content is compiled from publicly recorded biographical sources. Feel free to reuse, remix, and share with attribution.

## 🙏 Acknowledgments

- Historical facts condensed from public biographical references.
- Screenshots captured via Playwright headless Chromium.
- Built as a passion project to honor the man who electrified the world.

---

**Nikola Tesla** · 1856–1943 · *"The present is theirs; the future, for which I really worked, is mine."*
