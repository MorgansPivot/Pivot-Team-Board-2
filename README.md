[README.md](https://github.com/user-attachments/files/29718833/README.md)
# Accounts & Teams Directory

An interactive webpage displaying your organization's accounts and team structure.

## Files

- **index.html** — The main webpage (open this in a browser to view)
- **data.json** — Your organization data (keeps the webpage updated automatically)

## Features

- 📋 View all accounts with team members organized by role
- 🔍 Search by account name or person
- 🏷️ Filter by status (Active, Dormant)
- 📊 Quick stats dashboard
- 📱 Responsive design (works on mobile and desktop)

## Deploy to GitHub Pages

### Option 1: Web-based (easiest, no command line)

1. Go to github.com and create a new **Public** repository (e.g., `accounts-directory`)
2. Click **Add file** → **Upload files**
3. Drag both `index.html` and `data.json` into the upload area
4. Scroll to the bottom and click **Commit changes**
5. Go to **Settings** → **Pages** (scroll left to find it under "Code and automation")
6. Under **Build and deployment**, select:
   - **Source:** "Deploy from a branch"
   - **Branch:** "main"
   - **Folder:** "/ (root)"
   - Click **Save**
7. Within a minute, your site will be live at: `https://yourusername.github.io/accounts-directory/`

### Option 2: Using Git command line

```bash
git init
git add index.html data.json
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/yourusername/accounts-directory.git
git push -u origin main
```

Then follow steps 5-7 from Option 1 above.

## Updating Data

To update the directory with new accounts or people:

1. Edit `data.json` in your GitHub repo
2. Click the pencil icon to edit
3. Update the data
4. Scroll down and click **Commit changes**
5. Refresh the webpage — it'll automatically show the new data

## Customization

The webpage automatically reads from `data.json`. If you need to:

- **Change colors** — Edit the hex values in the `<style>` section of `index.html`
- **Change the title** — Find the `<h1>` tag and update it
- **Add new fields** — Edit `index.html` to display additional data from your JSON

## Questions?

If the page doesn't load, make sure:
- Both files (`index.html` and `data.json`) are in the same GitHub repo
- Your repo is set to **Public**
- You've enabled Pages in **Settings → Pages**
- You wait 2-3 minutes after enabling Pages for the site to build
