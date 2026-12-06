# Student Council Election Portal — S. M. Shetty High School & Junior College

A client-side, browser-based electronic voting system built for **Bunts Sangha's S. M. Shetty High School and Junior College** to conduct **Class CR Elections** and **Core Student Council Elections**.

## Election Flows

### 1. Class CR Elections
1. **Teacher Login (`login.html`)** — Enter teacher name, session password, stream (Science / Commerce / Arts), standard (11 / 12), and division.
2. **Candidate Setup (`setup.html`)** — Configure the number of Male and Female CR candidates and enter their names.
3. **Voting Booth (`vote.html`)** — Students select one Male CR and one Female CR candidate per ballot, with live vote counter and Web Audio API beep confirmation.
4. **Results (`result.html`)** — Password-protected results view with winner summary, pie chart (`Chart.js`), and CSV export.

### 2. Core Student Council Elections
1. **Teacher Login (`core_login.html`)** — Enter conducting teacher name and session password.
2. **Position & Candidate Setup (`core_setup.html`)** — Select active council positions (General Secretary, Assistant General Secretary, Cultural Secretary, Assistant Cultural Secretary) and enter candidate lists.
3. **Voting Booth (`core_vote.html`)** — Multi-position ballot interface with live vote counter and Web Audio API beep confirmation.
4. **Results (`core_result.html`)** — Password-protected results view with per-position winners, `Chart.js` pie charts, and CSV export.

## Running Locally

Open `index.html` or `login.html` directly in any modern web browser, or serve the folder with a local static server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploying to GitHub Pages

1. Create a new repository on GitHub and push the contents of this folder to the `main` branch.
2. In your GitHub repository, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **GitHub Actions**.
4. The included `.github/workflows/pages.yml` workflow will automatically publish the site.

## License

MIT License — see [LICENSE](LICENSE) for details.
