# Emerging Leaders Initiative website

A static, mobile-responsive website for GitHub Pages. No build tools or paid services required. Open index.html locally to preview.

## Publish
1. Create a public repository on GitHub (for example eli-website).
2. Extract the ZIP and upload index.html, style.css, app.js and README.md directly into the repository root. Commit the files.
3. Open repository Settings > Pages. Choose Deploy from a branch, main, / (root), Save.
4. The Pages settings will show the public URL once deployment succeeds.

## Maintain the database
The directory includes all 92 Indiana counties. Boone is Active; Benton and Tippecanoe are In Formation. The remaining 89 counties default to Seeking Interest, indicating that ELI welcomes prospective Youth Advocates, mentors and community partners to help establish a local program. Edit verifiedPrograms near the top of app.js to maintain county records. Supported statuses: Seeking Interest, In Formation, Active. Optionally add a url property for a program page.

## Connect applications
The Youth Advocate, Mentor, and Community Partner Google Forms are linked. To update a form, replace its public link in applicationLinks at the top of app.js. County selection is not automatically transferred to the external form; include a county question in each form. No data is transmitted or stored by the site itself. Use an appropriate privacy policy, permissions and safeguards for youth information before collecting applications. Never commit private applicant data or credentials to the public repository.

## Design and content
The forest green and gold identity is a proposed visual direction, not an official brand. Review copy, status records, eligibility requirements, and form links before launch. The site uses no externally hosted fonts, images or libraries.

## Program structure
The site describes the planned township, county, regional and state YAP network. The existing county directory remains the local entry point; its statuses do not imply that regional or statewide bodies are operational.
