# Greedy Piggies Website User Guide

This documentation provides an overview of the features, structure, and styling of the **Greedy Piggies** website, a game project documentation site.

## 1. Project Overview
**Greedy Piggies** is a strategy-based game centered around wealth, lying, and risk-management. The website serves as the central hub for game lore, trailers, and community engagement.

## 2. Global Site Elements
These elements appear across all pages to ensure a consistent user experience.

### Navigation Bar
* **Logo**: Clicking "GREEDY PIGGIES 🐷" returns the user to the home page (`index.html`).
* **Links**: Access to the Trailer, About Us, and Lore pages.
* **Join Discord**: A high-visibility button (`.btn-nav`) styled in the signature pink color.
* **Responsive Design**: On mobile devices, the navigation collapses into a hamburger menu.

### Footer
* **Project Info**: Lists the project as a UCA game project for 2026.
* **Social Media**: Links to official Instagram and TikTok accounts.
* **Legal**: Copyright information for `playgreedypiggies`.

---

## 3. Page-Specific Features: Lore Page
The Lore page is the most content-heavy section, divided into two main areas.

### Story Overview Rows
The top section uses a alternating layout to explain the game and its setting:
* **Game Overview**: Uses the image `Overview.jpeg`.
* **Setting & Atmosphere**: Uses the image `Settings.jpeg` and a "reverse" layout on desktop to place the text on the left and image on the right.

### Character Dossier ("Meet the Piggies")
This section features a 5-column grid showcasing the game's character archetypes:
* **The Old Money (NPC)**: Wit: 5, Worth: 5, Greed: 3.
* **The Nobody**: Wit: 4, Worth: 1, Greed: 1.
* **The Dictator**: Wit: 3, Worth: 5, Greed: 5.
* **The Nepo Piglet**: Wit: 3, Worth: 4, Greed: 5.
* **The Entrepreneur**: Wit: 1, Worth: 4, Greed: 4.

---

## 4. Visual Identity & Styling
The website uses a specific CSS variable-driven theme to maintain brand consistency:

| Element | Variable | Hex Code |
| :--- | :--- | :--- |
| Primary Pink | `--pig-pink` | `#dd17ec` |
| Primary Gold | `--gold` | `#ffcc00` |
| Background | `--bg-dark` | `#121212` |
| Nav Text | `--nav-white` | `#ffffff` |

### Key Interactive Effects
* **Character Stats Overlay**: Hovering over a character sprite reveals their Wit, Worth, and Greed ratings on a semi-transparent pink background.
* **Purple Glow**: Interactive boxes (department boxes and character cards) feature a `pig-pink` shadow (`rgba(221, 23, 236, 0.2)`) and border when hovered.
* **Image Framing**: Story images are housed in frames with gold corner accents.

---

## 5. Technical Specifications
* **Typography**: Uses `'Arial Black', Gadget, sans-serif` for headers and standard text, with `'Georgia', serif` used specifically for character bios to improve readability.
* **Mobile Responsiveness**:
    * Single-column stacking for story rows.
    * The 5-column character grid becomes a vertical list on small screens.
    * Image heights are reduced (e.g., `.img-frame` shrinks to `250px`) to prevent excessive scrolling.

### Hosting and Deployment via GitHub Pages

Integrating **GitHub Pages** into your workflow allows you to host the **Greedy Piggies** website for free directly from your repository. Below are the software-specific steps and requirements for this hosting method.

---

#### 1. Version Control Software
* **Git**: You must have Git installed to push your local code (HTML, CSS, and images) to the GitHub cloud.
* **GitHub Desktop (Optional)**: A visual interface if you prefer not to use the command line for pushing updates to the `main` branch.

#### 2. Repository Configuration
* **Root Directory**: To ensure the site loads correctly on GitHub Pages, the `index.html` file must stay in the root folder.
* **File Naming (Case Sensitivity)**: Unlike local Windows hosting, GitHub Pages is case-sensitive. If your sprite is named `OldMoney.png` in your folder, your code must match that exactly; otherwise, the image will break on the live site.

#### 3. Continuous Deployment
* **Automated Updates**: Every time you commit and push changes to your CSS or HTML, GitHub Pages automatically rebuilds the site, allowing you to see your "Meet the Piggies" grid updates in real-time.
* **Branch Management**: Most users deploy from the `main` branch, but you can set GitHub to host from a specific `/docs` folder if you want to keep your documentation separate from your game assets.

#### 4. HTTPS and Custom Domains
* **SSL Encryption**: GitHub Pages provides an automatic HTTPS certificate, ensuring that the **Join Discord** button and other external links are secure for users.
* **URL Structure**: By default, your site will be accessible at `https://[your-username].github.io/[repository-name]/`.