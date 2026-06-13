# CareScheduler - Healthcare Consultation UI Matrix

A production-ready, component-driven client tracking interface designed with a mobile-first approach. This project highlights advanced layout mathematics, high-fidelity responsive patterns, and semantic accessibility rules without relying on heavy external framework overhead.

## Live Demo
[Insert your live link here, e.g., GitHub Pages link]

## Architectural Highlights & Features
- **Centralized Design Token Engine:** Global layout assets are managed via native CSS Custom Properties, making the UI theme-swappable and easy to maintain.
- **2D Responsive Layout Grid:** The core scheduling module uses a dynamic `grid-template-columns` setup that adjusts perfectly to variable screen breakpoints without crashing text containers.
- **A11y (Accessibility) First Layout:** Structured with explicit HTML5 semantic section tags (`<main>`, `<aside>`, `<time>`), accessible fieldset legends, and functional hidden input state mappings for standard screen-readers.
- **BEM-Inspired CSS Directory:** Clean directory structure segregating global defaults (`reset.css`, `variables.css`) from functional components (`card.css`, `calendar.css`).

## File Structure
The project utilizes a clean layout separation layout model:
- `/css/base/` - System Resets, Token Variables
- `/css/components/` - Cards, Calendar Matrices, Status Badges, Navigation Shells
- `/` - Pure Semantic HTML5 viewports (`index`, `booking`, `dashboard`, `records`)