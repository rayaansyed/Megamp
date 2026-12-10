# Megamp – Battery Warranty Claims Dashboard

**Live dashboard:** https://rayaansyed.github.io/Megamp/  
**GitHub repository:** https://github.com/rayaansyed/Megamp

## Project overview

An interactive, responsive dashboard concept for managing battery warranty claims for Megamp Batteries. It provides a central interface for viewing claims and following their progress through the warranty workflow.

## Key features

- Dashboard overview with claim totals and status summaries.
- Claim register with search and status filtering.
- Workflow: **New → Inspection → Approved / Rejected**.
- Manual approval and rejection actions for claims under inspection.
- Inspection remarks and claim details.
- Claim status history and activity information.
- Claim registration and CSV export.
- Orange-and-black interface using the Megamp Batteries branding.
- Responsive layout and subtle hover interactions.

## Technology

- HTML5
- CSS3
- JavaScript
- Browser `localStorage` for demo data persistence
- GitHub for source-code hosting
- GitHub Pages for public website deployment

## Project files

| File | Purpose |
|---|---|
| `index.html` | Dashboard application |
| `megamp-logo.webp` | Megamp Batteries logo asset |
| `proposal.pdf` | Proposed backend architecture |
| `notes.txt` | Future improvements and implementation notes |

## Backend proposal

The accompanying proposal outlines a possible production backend using **FastAPI** and **PostgreSQL**, including claim data storage and role-based access. This backend is a proposal; the current published dashboard is a frontend demonstration.

## Important demo note

Claim data and status changes are stored in the visitor's browser using `localStorage`. Changes made by one visitor are not shared with other visitors. A central backend and database would be needed for shared, multi-user claim management.

## Run locally

Download or clone this repository, then open `index.html` in a modern browser. The live version is available at the dashboard link above.

---

**Project:** Megamp Battery Warranty Claims Dashboard  
**Developer:** Syed Mohammed Rayaan
