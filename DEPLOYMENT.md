# BWW Engineering website

English-language static business website for BWW Engineering, redesigned around technology licensing, engineering services, equipment and manufacturing partnerships.

## Run locally
Open `index.html` in a browser, or run:
```sh
python -m http.server 8080
```
Open http://localhost:8080/.

## Deploy to GitHub Pages
1. Create a separate repository named `bwwengineering` (do not overwrite the personal blog).
2. Upload the **contents** of this folder to the repository root, including `.nojekyll`.
3. In repository **Settings → Pages**, select **Deploy from a branch**, choose `main` and `/ (root)`, then Save.
4. Verify the GitHub Pages URL and test all pages and inquiry flow before changing any DNS or custom domain settings.
5. When approved, follow GitHub's official custom domain instructions and the domain registrar's DNS instructions to switch `bwwengineering.com`. Keep the current site running until the new site is verified. Do not add a CNAME file or change DNS prematurely.

## Content and launch checks
- Original imagery and logo reused from the existing BWW website. All images are local, so DNS changes will not affect them.
- The reference capacity of 100 t/day is supplied by the owner. Clarify whether this is finished starch or feedstock before using it in quotations.
- Reference project descriptions are deliberately cautious. Confirm individual project role, dates, and permission to use each image prior to production launch.
- Rasper and centrifugal sieve tables use historical published model data. Confirm against DWG/BOM before publishing firm technical specifications.
- No unverifiable ISO certification, global project counts or extraction-efficiency guarantees are included.
- Price by quotation only until the owner approves a commercial price list.
- Inquiry form uses a mailto draft and a copy function; this static site has no server-side submission or storage. Test real email delivery yourself. A hosted form service may be connected later with consent.
- Contact details match the published BWW website as checked during redesign: bwwengineering@gmail.com and +64 28 8520 8995. Confirm before deployment.
- Core former solution/product/project routes are retained. Existing French/Spanish translations, detailed historic articles and additional project galleries are not yet migrated. Review old site URLs and add redirects or migrate remaining content before switching the custom domain.
- No DWG files, BOM, confidential drawings or proprietary design dimensions are published in the repository.
