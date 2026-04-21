# Resource Portal User Guide

This documentation provides an overview of the features, structure, and technical implementation of the **Resource Portal**, a centralized hub built to organize project documentation and automate team workflows.

---

## 1. Project Overview
The **Resource Portal** was created to solve the "Discord noise" problem—where vital links and instructions were frequently lost in active chat channels. It serves as a single source of truth for the production pipeline, housing design documents, asset lists, and automation guides.

## 2. Global Site Elements
The portal uses a lightweight, semantic HTML5 structure to ensure fast load times and clear information hierarchy.

### Layout & Navigation
* **Centralized Hub**: The site uses a max-width container (`800px`) and centered margins to keep documentation readable and professional.
* **Semantic Sections**: Each resource is housed within a `<section>` tag with significant bottom margins (`50px`) to prevent visual clutter.
* **Direct Access**: All external platforms (Figma, ClickUp, GDD) are accessible via high-visibility `<a>` tags styled for clarity.

### Visual Styling
The portal utilizes a soft, readable color palette to differentiate it from standard technical documentation:
* **Background**: A light pink (`#ffecf9`) to keep the interface approachable.
* **Typography**: Uses `system-ui` for a modern, clean look that adapts to the user's operating system.
* **Color Contrast**: Deep purple text (`#5c2376`) ensures high readability and accessibility.

---

## 3. Resource & Automation Features
The portal is divided into functional categories that support the team's daily operations.

### Project Management Links
Each section includes a brief explanation of the tool's purpose and a direct link i.e:
* **Figma**: Defined as the "online whiteboard" for research and design concepts.
* **ClickUp**: The primary destination for task tracking and production milestones.

### Discord Bot Documentation
To ensure team members use automation tools correctly, the portal provides step-by-step guidance:
* **Ticket Bot**: Instructions for raising support or review requests.
* **Asset Drop-off Bot**: Detailed lists using `<ol>` and `<ul>` tags to guide the submission process.
* **Accountability**: Every resource lists a **Document Creator**, giving the team a clear point of contact for specific questions.

---

## 4. Technical Specifications
The portal is a static site built for maintainability and speed.

| Element | Specification |
| :--- | :--- |
| **Languages** | HTML5, CSS3 |
| **Structure** | Semantic Tags (`<header>`, `<main>`, `<section>`) |
| **Styling** | Internal CSS `<style>` block |
| **Lists** | Ordered (`<ol>`) for steps, Unordered (`<ul>`) for features |

### Responsive & Clean Code
* **Spacing**: Utilizes `line-height: 1.6` and `margin-bottom: 15px` for headers to ensure text isn't cramped.
* **Flexibility**: Designed to be lightweight so it can be viewed on mobile or desktop without heavy resource loading.

---

## 5. Hosting and Deployment via GitHub Pages
The portal is hosted using **GitHub Pages**, providing free, reliable access to the team 24/7.

### 1. Deployment Workflow
* **GitHub Repository**: The code is pushed to a dedicated repository.
* **Location**: Accessed by this structure `https://[your-username].github.io/[repository-name]/`.
* **Live Updates**: Changes pushed to the `main` branch are automatically deployed, though users may need to hard-refresh to clear the browser cache.

### 2. Implementation Requirements
* **Root Directory**: The `index.html` must be correctly placed to ensure the GitHub Pages crawler can serve the site.
* **SSL Security**: GitHub Pages provides automatic HTTPS, ensuring all links to Figma and ClickUp are handled securely.

--- 