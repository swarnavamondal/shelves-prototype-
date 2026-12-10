# SHELVES (Prototype)

The first prototype of **Shelves**, a student-focused hub that brings together assignments, learning materials, community, and account features in one place.

> ⚠️ This is an early prototype. Some sections are placeholders and the UI is still under development.

## Features

| Page | File | Status |
|------|------|--------|
| Home / landing page | `index.html` | Done: navigation grid with four sections |
| Assignments dashboard | `assignments.html` | Done: table of assignment name, submission date, and marks |
| Learning Materials | `learning_materials.html` | Page present |
| Community | n/a | Placeholder (not linked yet) |
| Account | n/a | Placeholder (not linked yet) |

### Home page
The landing page shows the **SHELVES** title and a 2×2 grid linking to Assignments, Learning Material, Community, and Account.

### Assignments dashboard
A dark-themed table listing each assignment with its submission date and marks. The sample data currently includes:

- FJ-1 Numerical Methods and Analysis
- FJ-2 Operating Systems
- LLJ-1 Advanced Programming Practice

Assignment data is currently hard-coded in the HTML.

## Tech Stack

- **HTML5 / CSS3** for the front end
- **Tailwind CSS** (via CDN) on the assignments page
- **Google Fonts**: Montserrat, Arimo, Inter
- `backend/` folder for server-side code (work in progress)
- `src/` folder for additional source files

## Project Structure

```
shelves-prototype-/
├── .vscode/                  # Editor settings
├── backend/                  # Backend code
├── src/                      # Source files
├── index.html                # Home page
├── first_page.css            # Styles for the home page
├── assignments.html          # Assignments dashboard
├── assignments.css           # Styles for the assignments page
├── learning_materials.html   # Learning materials page
├── learning_materials.css    # Styles for the learning materials page
└── README.md
```

## Getting Started

### Prerequisites
- A modern web browser
- A local web server (recommended, see note below)

### Run locally

1. Clone the repository:
   ```bash
   git clone https://github.com/swarnavamondal/shelves-prototype-.git
   cd shelves-prototype-
   ```

2. Serve the project from the repository root. For example, with the VS Code **Live Server** extension (right-click `index.html` → *Open with Live Server*), or with Python:
   ```bash
   python -m http.server 8000
   ```
   Then open <http://localhost:8000>.

> **Note:** Stylesheet and page links use root-relative paths (e.g. `/first_page.css`, `/assignments.html`). Opening the HTML files directly with `file://` will break styling and navigation, so use a local server.

## Roadmap

- [ ] Build out the Community page
- [ ] Build out the Account page (login / profile)
- [ ] Load assignments dynamically from the backend instead of hard-coded rows
- [ ] Add upload/download support for learning materials
- [ ] Responsive and accessibility improvements

## Contributing

This is a personal prototype, but suggestions are welcome. Feel free to open an issue or submit a pull request.

## Author

**Swarnava Mondal**: [@swarnavamondal](https://github.com/swarnavamondal)
