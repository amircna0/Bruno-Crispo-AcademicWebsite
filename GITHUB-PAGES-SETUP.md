# Publishing the website on GitHub Pages

This guide moves the website to Bruno Crispo's own GitHub account (`brunocrispo`), publishes it for free with GitHub Pages at **https://brunocrispo.github.io/**, and makes the university page **disi.unitn.it/~crispo** forward visitors there.

It takes about 15–20 minutes and only needs to be done once. Afterwards the website updates itself whenever a file is edited on GitHub.

| Part | What happens | Time |
|---|---|---|
| A | Copy the website to your GitHub account | 2 min |
| B | Turn on GitHub Pages | 2 min |
| C | Forward the university page to the new website | 5–10 min |

---

## Part A: Copy the website to your GitHub account

1. Sign in to [github.com](https://github.com) as **brunocrispo**.
2. Open **[github.com/new/import](https://github.com/new/import)**.
3. Fill in:

   | Field | Value |
   |---|---|
   | Your old repository's clone URL | `https://github.com/amircna0/Bruno-Crispo-AcademicWebsite` |
   | Owner | `brunocrispo` |
   | Repository name | `brunocrispo.github.io` (exactly this, so the address is `https://brunocrispo.github.io/`) |
   | Visibility | Public |

4. Click **Begin import** and wait until GitHub says it is done.

You now have your own complete copy of the website, including the build instructions GitHub needs (`.github/workflows/hugo.yml`).

## Part B: Turn on GitHub Pages

5. Open **[Settings → Pages](https://github.com/brunocrispo/brunocrispo.github.io/settings/pages)**. Under **Build and deployment**, set **Source** to **GitHub Actions**. Nothing else needs changing.
6. Open the **[Actions](https://github.com/brunocrispo/brunocrispo.github.io/actions)** tab.
   - If GitHub asks to enable workflows, click the green button to enable them.
   - Click **Build and deploy website** in the list on the left, then **Run workflow** on the right, then the green **Run workflow** button.
7. After 1–2 minutes the run shows a green check mark. Open **https://brunocrispo.github.io/**: the website is live.

> **If the run shows a red ✗:** check step 5 (Source must be "GitHub Actions"), then open the run and click **Re-run all jobs**.

## Part C: Forward disi.unitn.it/~crispo to the new website

8. Connect to your DISI account with a file-transfer program such as WinSCP (Windows), Cyberduck (Mac) or FileZilla, using your UniTN login. If you don't know the server name, ask DISI IT support:
   > Which server and method (SFTP/SSH) do I use to upload files to my personal page at disi.unitn.it/~crispo?
9. Open the folder **`public_html`**. First download everything in it to your computer as a backup, so the old site can be restored at any time.
10. Delete or rename the old **`index.shtml`** in `public_html`. This matters: if it stays, the server may keep showing the old page.
11. Download the forwarding page **[`university-redirect/index.html`](university-redirect/index.html)** from this repository (open it, then click the download icon) and upload it into `public_html`. It is already set up for `https://brunocrispo.github.io/`.
12. Open **https://disi.unitn.it/~crispo/**: it should jump straight to the new website.

The other old `.shtml` pages can stay or be deleted; nothing on the new site links to them.

---

## Updating the website later

All content lives in plain text files in the repository:

| File | Content |
|---|---|
| `data/news.yaml` | News |
| `data/selected_publications.yaml` | Selected publications |
| `data/students.yaml` | Students (Mentorship page) |
| `data/projects.yaml` | Research projects |
| `data/events.yaml` | Professional activities |
| `hugo.toml` | Contact details, menu, Google Scholar link |

Each file explains its format at the top. To change something, open the file on GitHub, click the **pencil icon**, edit, and click **Commit changes**. The website updates by itself within about two minutes, and nothing needs to be uploaded to the university server again.

The full publication list on the Publications page is loaded live from OpenAlex, so new papers appear automatically.

## Optional

- **Let someone help with edits:** Settings → Collaborators → Add people.
- **Personal domain:** a domain such as `brunocrispo.com` (about €10–15 per year) can be connected under Settings → Pages → Custom domain. If you do this, also update the address in the university `index.html`.
- **If the Actions tab shows no "Build and deploy website" workflow:** on the Code tab click **Add file → Create new file**, name it `.github/workflows/hugo.yml`, paste in the contents of [`hugo.yml`](https://github.com/amircna0/Bruno-Crispo-AcademicWebsite/blob/main/.github/workflows/hugo.yml) from the original repository, click **Commit changes**, then continue with step 6.
