# Project Documentation: Automated JSDoc Workflow

This document serves as the complete technical manual for the project's documentation system. It covers the source code documentation, the automated build pipeline, and the software stack involved.

---

## Countdown Timer API Guide

This project provides a simple, automated countdown timer that updates the DOM every second. It calculates the difference between a target `launchDate` and the current system time.

### 1. Requirements (The HTML Contract)
The script expects specific `id` attributes to exist in your HTML. If these elements are missing, the script will throw a null reference error.

| Element ID | Purpose |
| :--- | :--- |
| `days` | Displays the remaining full days. |
| `hours` | Displays the remaining hours (0-23). |
| `mins` | Displays the remaining minutes (0-59). |
| `countdown` | The container that receives the "RELEASED!" message when finished. |

### 2. Core Logic
The application logic is driven by two main components:

* **launchDate (Constant):** The Unix Timestamp of the target release. To change the date, edit the string inside the `new Date()` constructor in `script.js`.
* **timer (Interval):** A function running every 1000ms that captures current time, calculates the distance, updates the UI, and clears itself once the distance is less than zero.

---

## The Software Stack

This project uses a "Documentation as Code" approach. Even though there is no local hosting, these tools work together in a cloud pipeline to generate your files.

| Software | Role | Why we use it |
| :--- | :--- | :--- |
| **JSDoc (v4.0+)** | The "Compiler" | The engine that scans `script.js` and converts `/** comments */` into HTML. |
| **Node.js (v20)** | The "Environment" | The runtime that allows JSDoc to run on the server. |
| **GitHub Actions** | The "Orchestrator" | The platform that spins up a virtual Linux server to run the build on every push. |
| **NPM** | The "Installer" | Used to fetch JSDoc onto the temporary runner without needing a `package.json`. |

---

## GitHub Actions Configuration
**File Path:** `.github/workflows/deploy-docs.yml`

This workflow installs JSDoc globally on a Linux runner, generates the HTML from your root directory, and saves it as a downloadable ZIP artifact.

```yaml
name: Generate JSDoc Artifacts

on:
  push:
    branches: ["main"]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Global Install JSDoc
        run: npm install -g jsdoc

      - name: Generate HTML
        # Uses your config to parse script.js into the ./docs folder
        run: jsdoc -c jsdoc.json ./script.js

      - name: Save Documentation as Artifact
        uses: actions/upload-artifact@v4
        with:
          name: jsdoc-documentation
          path: ./docs/
          retention-days: 5
```

---

## JSDoc Configuration
**File Path:** `jsdoc.json`

This configuration file tells the JSDoc engine exactly which file to scan and where to output the resulting HTML.

```json
{
    "source": {
        "include": ["./script.js"]
    },
    "opts": {
        "destination": "./docs",
        "recurse": false
    }
}
```

---

## Documented Source Code (script.js)

```javascript
/**
 * The target release date converted to a Unix timestamp (milliseconds).
 * @type {number}
 * @constant
 */
const launchDate = new Date("April 24, 2026 12:00:00").getTime();

/**
 * Timer interval that updates the countdown display every second.
 * This function calculates the remaining time and updates the DOM.
 * @type {ReturnType<typeof setInterval>}
 */
const timer = setInterval(function() {
    const now = new Date().getTime();
    const distance = launchDate - now;

    // Time calculations
    const days = Math.floor(distance / (1000 * 60 * 60 * 24));
    const hours = Math.floor((distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
    const minutes = Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60));

    // Output the results
    document.getElementById("days").innerText = days;
    document.getElementById("hours").innerText = hours;
    document.getElementById("mins").innerText = minutes;

    // If countdown is finished
    if (distance < 0) {
        clearInterval(timer);
        document.getElementById("countdown").innerHTML = "<h2 style='color:var(--gold)'>RELEASED!</h2>";
    }
}, 1000);
```

---

## How to Access Your Documentation
1.  **Push Changes:** Push your `script.js`, `jsdoc.json`, and the YAML workflow to your GitHub `main` branch.
2.  **Monitor Actions:** Go to the **Actions** tab in your repository.
3.  **Download ZIP:** Click on the most recent successful workflow run. Scroll to the bottom to find the **Artifacts** section and click **jsdoc-documentation**.
4.  **View:** Unzip the downloaded file and open `index.html` in any web browser.