# CS648 – Assignment 3 (Vecta Corporation)

This repo contains **Assignment 3** completed in two parts:

- **Part 1** – Typography & basic selectors on a single page using an **external stylesheet**.
- **Part 2** – Five-page site sharing **one external stylesheet**, using the required colors/layout and **CSS3 selectors**.

---

## Folder Structure

Part 1/
index.html
styles/
style.css

Part 2/
index.html
aboutus.html
solutions.html
pricing.html
contactus.html
styles/
style.css
images/
header.gif
logo_vprospect.gif
logo_vconvert.gif
logo_vretain.gif
head_agnes.gif
head_damon.gif
head_herbert.gif
head_mike.gif
head_wilbur.gif

---

## How to View

- **Part 1:** open `Part 1/index.html` in a browser.  
- **Part 2:** open `Part 2/index.html` and use the left nav to visit other pages.

> Tip: In VS Code, the **Live Server** extension helps with auto-refresh.

---

## What’s Implemented

### Part 1
- External CSS only (`Part 1/styles/style.css`), no inline styles.
- Body: **Arial**, **1em**, **line-height 2em**, **background `#EDEDED`**.
- Headings (h1–h6): underline **`1px solid #929CA4`**.
- First letter of the **first paragraph** is **30px** using:  
  `body p:first-of-type::first-letter`
- Solution titles (“vProspect 2.0”, “vConvert 2.0”, “vRetain 1.0”) styled via `.solution` (**red + bold**).
- Two testimonial paragraphs have IDs; italic + ~50px indent.
- External link states (LVHA) via `a[href^="http"]`.
- Management Team list: bullets removed; **first item blue**, **last item red**.

### Part 2
- **Single external stylesheet** for all 5 pages (`Part 2/styles/style.css`); no `<body style="...">`.
- Page box: **960px width**, margins `0 0 0 20px`, **Arial 1em / 2em**, **background `#EDEDED`**.
- Left navigation: vertical, bullets removed, **red underlined links**; nested sub-links under **Solutions**.
- Headings: **bg `#DFE3E6`**, **border `#929CA4`**, **text `#CC1C0D`**, rounded corners, left padding.
- **Home page:** embedded `<style>` bolds the **first line** of the three solution paragraphs using CSS3 selectors (no extra HTML classes).
- Logos on Home/Solutions align to the top with a small gap.
- **About Us:** each bio in a `<section>`; headshots are **circular with a red ring**; no white cards.
- **Pricing:** four **equal-height** cards with light-grey borders, small logos on the first three, and **colored horizontal bars**:
  - Card 1 **red**, Card 2 **teal**, Card 3 **purple**, Card 4 (**Enterprise**) **black**.
  - Enterprise card **has no logo** but matches size/spacing with others.

---

## Colors Used

- Red: `#CC1C0D`  
- Light Grey (headings bg): `#DFE3E6`  
- Dark Grey (borders): `#929CA4`  
- Teal (pricing bar): `#37A4A4`  
- Purple (pricing bar): `#685288`

---

## Author
Your Name  
Course / Section
