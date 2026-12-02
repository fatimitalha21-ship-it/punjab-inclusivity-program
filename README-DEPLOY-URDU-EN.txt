# Punjab Inclusivity Program — GitHub Pages deployment

## Files
This is the supplied website prepared for GitHub Pages. The homepage is named `index.html`, and `CNAME` is set to `punjabinclusivityprogram.site`. Original HTML pages, images, `robots.txt`, and `sitemap.xml` are included.

## Publish
1. Sign in to GitHub and create a **new public repository** (suggested name: `punjab-inclusivity-program`). Do not initialize it with a README, license, or `.gitignore`.
2. Extract this ZIP on your computer.
3. Open the repository → **Add file → Upload files**. Upload all files and folders from the extracted folder, including hidden files/folders `.github`, `.nojekyll`, and `CNAME` (Windows may hide dotfiles; ensure these are included).
4. Commit to branch `main`.
5. Repository → **Settings → Pages**. Under **Build and deployment**, choose **GitHub Actions**. The workflow in `.github/workflows/pages.yml` should run automatically. Check the **Actions** tab until it shows a successful deployment.
6. In Pages settings, verify the custom domain is `punjabinclusivityprogram.site` and enable **Enforce HTTPS** once the certificate is ready.

## Hostinger DNS
In Hostinger → Domains → `punjabinclusivityprogram.site` → DNS/Nameservers → DNS records:
- Remove/replace old Netlify records only after you're ready to switch traffic.
- Apex/root (`@`) A records for GitHub Pages:
  - `185.199.108.153`
  - `185.199.109.153`
  - `185.199.110.153`
  - `185.199.111.153`
- Apex/root (`@`) AAAA records (IPv6):
  - `2606:50c0:8000::153`
  - `2606:50c0:8001::153`
  - `2606:50c0:8002::153`
  - `2606:50c0:8003::153`
- `www` CNAME → `YOUR-GITHUB-USERNAME.github.io` (replace with your actual GitHub username; no `https://` and no path).

If Hostinger has conflicting A/AAAA/CNAME records for `@` or `www`, remove those conflicting records and use the GitHub records above. DNS and HTTPS activation can take time (often minutes to 24–48 hours).

## Important
- Keep the CNAME filename exactly `CNAME` and its content exactly the custom domain.
- Your GitHub username is needed for the `www` DNS CNAME target.
- Test the GitHub Pages URL before changing DNS. Then switch DNS to avoid unnecessary downtime.
- A repository upload does not grant ChatGPT direct ongoing write access to your GitHub account. For future edits, upload the changed file(s) here or connect a supported GitHub workflow/app if available; I can prepare commits/files, but this chat currently has no GitHub repository write connection.
