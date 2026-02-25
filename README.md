# Planex X Frontend Assessment

A responsive single-page mobile app interface recreation for **Planex X** membership selection screen.

This project was built as part of a frontend assessment to closely match the provided design using **HTML**, **CSS**, **JavaScript**, and **Bootstrap 5**.

## Features Implemented

- Pixel-perfect recreation of the provided mobile design (iPhone-like frame on desktop, full-screen on mobile)
- Fully responsive layout (desktop → tablet → mobile)
- Local Bootstrap 5 integration (no CDN in production build)
- Interactive membership cards:
  - **Foundation Membership** and **Economy Membership** sections are **open by default**
  - Click headers to collapse/expand descriptions (using Bootstrap Collapse)
- Hamburger menu toggle (offcanvas sidebar)
- "Choose Membership" button opens a modal with:
  - Pre-filled name (Peter)
  - Email input with basic client-side validation
  - Radio buttons to select plan
  - Success alert on valid submission
- Exact color matching for the four recommendation cards:
  - Bernard → Hot pink/magenta (#ff69b4)
  - Nathaniel → Lime green (#32cd32)
  - Caroline (117) → Gold/yellow (#ffd700)
  - Caroline (321) → Hot pink/magenta (#ff69b4)

## Tech Stack

- **HTML5**
- **CSS3** (with custom styles)
- **Bootstrap 5.3** (grid, components, collapse, modal, offcanvas)
- **JavaScript** (vanilla + Bootstrap JS for interactivity)
- **Bootstrap Icons** (via CDN)

## Project Structure

```
ff-frontend-task/
├── css/
│   └── bootstrap.min.css          ← local Bootstrap CSS
│   └── (other Bootstrap CSS files)
├── js/
│   └── bootstrap.bundle.min.js    ← local Bootstrap JS (includes Popper)
│   └── (other Bootstrap JS files)
├── index.html                     ← main page
└── README.md                      ← this file
```

## How to Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/go-isele/FF-Frontend-Submission
   cd FF-Frontend-Submission
   ```

2. Open `index.html` in any modern browser:
    - Double-click the file, or
    - Use a local server (recommended):
      ```bash
      # Using Python (built-in)
      python -m http.server 8000
      ```
      Then visit: http://localhost:8000

No build step or dependencies required.

## Screenshots

*(Add screenshots here later if you want – e.g. desktop view with phone frame, mobile view, modal open, etc.)*

## Development Notes

- Used local Bootstrap files as provided in the assessment folder
- Name changed to **Peter** as per latest requirement
- Membership cards are expanded by default (with chevrons rotated accordingly)
- Simple email validation in modal using regex
- Clean, semantic HTML structure with Bootstrap classes wherever possible

## Commit History Highlights

- `Initial commit` – basic HTML structure + phone frame
- `Add local Bootstrap` – integrate provided css/js files
- `Implement welcome & stat cards` – profile card + four colored recommendation cards
- `Add membership sections` – collapsible (open by default) Foundation & Economy cards
- `Add modal & form validation` – membership selection modal with JS validation
- `Polish colors & responsiveness` – exact color match + mobile fixes
- `Final touches` – footer, icons, console message
