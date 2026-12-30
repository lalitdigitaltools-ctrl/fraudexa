FRAUDEXA WHITE LEGAL FOOTER - STEP BY STEP

FILES
- legal-support.html
- privacy-policy.html
- terms-of-use.html
- refund-policy.html
- contact-us.html
- footer-snippet.html

STEP 1 - BACKUP
Open your FRAUDEXA project folder in VS Code. Make a copy of index.html named index-backup.html. Do not edit server.js or backend files.

STEP 2 - ADD PAGES
Copy the five HTML pages into the SAME folder where index.html is located (repository root). Do not put them in a subfolder for these /page.html links to work.

STEP 3 - ADD FOOTER
Open footer-snippet.html. Copy only the <div class="footer-legal">...</div> block.
Open index.html and find the existing <footer>. Inside its existing <div class="wrap foot">, paste the copied block as a new child column. Keep existing footer text and install button.

STEP 4 - ADD CSS
In footer-snippet.html, copy the CSS rules beginning .footer-legal and ending at the final } (do not copy the outer <style> tags if pasting inside the existing style block).
Paste before </style> in index.html. Save.

STEP 5 - LOCAL TEST
Open index.html in browser. Click Legal & Support arrow and check the menu opens. The page links will work once the five HTML files are in the same root folder.

STEP 6 - GITHUB
In VS Code Source Control, stage the six changed/new files, write commit message:
Add white legal pages and expandable footer
Click Commit, then Sync Changes / Push. If you use terminal:
git add index.html legal-support.html privacy-policy.html terms-of-use.html refund-policy.html contact-us.html
git commit -m "Add white legal pages and expandable footer"
git push origin main

STEP 7 - LIVE
If GitHub Pages publishes from main / root, pushing to main triggers deployment automatically. Check repository Actions or Settings > Pages. Wait for deployment to finish, then test:
https://fraudexa.in/legal-support.html
https://fraudexa.in/privacy-policy.html
https://fraudexa.in/terms-of-use.html
https://fraudexa.in/refund-policy.html
https://fraudexa.in/contact-us.html
Also open https://fraudexa.in in a private/incognito tab and test the Legal & Support dropdown. GitHub Pages may take several minutes to publish.

IMPORTANT
- Do not overwrite your current index.html with this package.
- This package contains the footer insertion snippet, not a complete replacement index.html.
- If your GitHub Pages publishing source is not main / root, the files must be placed in the configured publishing folder instead.
- Review the policy wording against your real data handling, retention, cancellation and refund practices before relying on it. This is a starter draft, not lawyer-reviewed legal advice.
