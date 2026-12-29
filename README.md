# Resume Builder – Interactive Resume Editor

A customizable, browser-based resume builder that allows users to create, edit, preview, import and export professional resumes in PDF format.

## Overview

Resume Builder is a lightweight web application developed using HTML, CSS and JavaScript. It provides an interactive editing interface alongside a live resume preview, allowing users to customize their resumes without requiring additional software or account registration.

Users can manage different resume sections, customize the document's appearance and export their completed resumes as PDF files.

## Features

### Resume Management
- Add and edit personal information.
- Manage education and academic qualifications.
- Add technical skills and project details.
- Include internships and professional experience.
- Manage certifications and achievements.
- Add, delete and reorder resume entries.
- Show or hide individual resume sections.

### Customization
- Multiple font options.
- Adjustable font sizes and line spacing.
- Customizable section spacing and page margins.
- Multiple accent colour options.
- Live resume preview.
- Direct editing within the resume preview.

### Import and Export
- Import existing resumes from PDF files.
- Import resumes from DOCX files.
- Export completed resumes as PDF through the browser's print functionality.
- A4 page layout.

### Data Persistence
- Automatically saves resume information using browser local storage.
- Retains saved information when the application is reopened in the same browser.
- No backend or database required.

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Styling and responsive layout |
| JavaScript | Application functionality and interactions |
| Browser Local Storage | Saving resume information |
| PDF.js | PDF text extraction |
| Mammoth.js | DOCX text extraction |
| Google Fonts | Typography |
| Git | Version control |
| GitHub Pages | Deployment and hosting |

## Project Structure

```text
Resume-Builder/
│
├── index.html
├── README.md
├── .gitignore
├── LICENSE
│
└── assets/
    └── screenshots/
```

## Getting Started

### Prerequisites

- A modern web browser.
- Git (optional, for cloning the repository).

### Installation

1. Clone the repository:

```bash
git clone https://github.com/shriyapradyuthi/Resume-Builder.git
```

2. Navigate to the project directory:

```bash
cd Resume-Builder
```

3. Open `index.html` in your web browser.

No additional installation or build process is required.

## How to Use

1. Open the application in your browser.
2. Enter your personal information.
3. Add your education, technical skills, projects and experience.
4. Customize the resume's fonts, colours and layout.
5. Review and edit the resume using the live preview.
6. Import an existing PDF or DOCX resume if required.
7. Select **Download PDF** to export your completed resume.
8. Choose Save as PDF in the browser's print dialog.

## Data and Privacy

- Resume information is stored locally in the browser using localStorage.
- The application does not use a backend server or remote database.
- Resume information is not intentionally transmitted to an application server.
- PDF and DOCX import libraries are loaded from external CDNs when required.
- Google Fonts are loaded externally.

Clearing browser storage may remove previously saved resume information. Users should maintain their own copies of exported resumes.

## Limitations

- Resume data is stored separately in each browser and device.
- There is no cloud synchronization or user authentication.
- PDF and DOCX imports use approximate text extraction, so imported information requires manual review.
- Scanned PDFs without extractable text are not supported.
- PDF export relies on the browser's print functionality.

## Future Improvements

- Multiple professional resume templates.
- More advanced PDF formatting and pagination.
- Resume data export and backup functionality.
- Additional customization options.
- Improved resume import and section recognition.
- Print layout optimization.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

**Developed as a personal web development project.**