# Braswell Bengal Bots Website

Website for FIRST Tech Challenge Team 15878 at Ray Braswell High School, hosted free on GitHub Pages.

## Structure

```
index.html      Home
about.html      Mission, team facts, coaches
join.html       Recruitment, roles, dues, how to join
calendar.html   Meeting times & season timeline
gallery.html    Photo gallery
sponsors.html   Why sponsor, tiers, sponsor logos
contact.html    Contact info
assets/
  css/style.css   Design system (Montserrat/Inter, Bengal red & black)
  js/main.js      Mobile menu + animated counters
  images/logo.png Team logo
```

## How to publish (one time, ~5 minutes)

1. Sign in at github.com → **+** → **New repository**
2. Name it `BraswellBengalBots`, set **Public**, click **Create repository**
3. Click **uploading an existing file**, drag in ALL files and the assets folder from this folder, click **Commit changes**
4. Go to **Settings → Pages**, under "Branch" choose `main` and `/ (root)`, click **Save**
5. Wait 1-2 minutes. The site is live at the URL shown on that Pages screen

Tip: if drag-and-drop skips the folder structure, upload via "Add file → Upload files" and drag the whole bengalbots-site folder contents in one go (folders are preserved).

## How to update later

Open the repo on GitHub → click any file → pencil icon → edit → **Commit changes**. Live in about a minute.

## To customize

- **Impact counters** (homepage): volunteer hours, awards, outreach events are placeholders — edit the `data-count` numbers in index.html
- **Gallery photos**: upload photos to `assets/images/`, then replace a placeholder tile like this:
  ```html
  <div class="ph"><img src="assets/images/photo1.jpg" alt="Robot at competition"></div>
  ```
- **Season dates**: update calendar.html when official dates are announced
- **Sponsor logos**: replace the "Coming soon" cards in sponsors.html as sponsors join
- **Sponsor tier amounts**: adjust in sponsors.html if needed

## Only optional cost

A custom domain (e.g. braswellbengalbots.org, ~$10-12/year) can be added in Settings → Pages → Custom domain. The free github.io URL works forever.
