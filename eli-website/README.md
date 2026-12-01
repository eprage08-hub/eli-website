# Emerging Leaders Initiative website

A static, mobile-responsive website for GitHub Pages. No build tools or paid services required. Open index.html locally to preview.

## Publish
1. Create a public repository on GitHub (for example eli-website).
2. Extract the ZIP and upload index.html, style.css, app.js and README.md directly into the repository root. Commit the files.
3. Open repository Settings > Pages. Choose Deploy from a branch, main, / (root), Save.
4. The Pages settings will show the public URL once deployment succeeds.

## Maintain the database
The directory includes all 92 Indiana counties. No active programs or contacts are asserted without verification. Edit verifiedPrograms near the top of app.js to add confirmed records. For example:

```js
const verifiedPrograms = {
  'Boone': {status:'In formation',description:'Add a verified description here.'}
};
```

This example is illustrative, not a verified status. Supported statuses: Not confirmed, In formation, Active. Optionally add a url property for a program page.

## Connect applications
Create separate application forms using a suitable form provider, and paste their public links into applicationLinks at the top of app.js. County selection is not automatically transferred to the external form; include a county question in each form. Until configured, the site explicitly indicates that applications are unavailable. No data is transmitted or stored by the site itself. Use an appropriate privacy policy, permissions and safeguards for youth information before collecting applications. Never commit private applicant data or credentials to the public repository.

## Design and content
The forest green and gold identity is a proposed visual direction, not an official brand. Review copy, status records, eligibility requirements, and form links before launch. The site uses no externally hosted fonts, images or libraries.
