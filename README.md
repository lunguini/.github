# Maintaining the Lunguini profile

The organization overview reads [profile/README.md](profile/README.md) from the default branch of the public `lunguini/.github` repository. Project descriptions, ordering, and links are edited directly in that file.

- **Add a project.** Confirm the repo and setup instructions are public and the project is ready for new users. Add a table cell with a short description, repository link, and one useful next step. Keep each row to three projects.
- **Feature or reorder a project.** Move its entire table cell to the desired row and column. The first row gets the most visibility.
- **Remove a project.** Delete its cell and rebalance the rows. Remove its logo if it has no remaining references.
- **Update branding.** The Linguini mascot lives in `assets/branding/lunguini_github.png`. The project marks come from the corresponding repositories. Rum uses its macOS app icon and Retro Tools uses its favicon. The gocker and Smolify marks are resized copies of their README header and logo assets. Keep the linked project name as text so the logo can use empty alternative text.
- **Review a change.** Check links signed out and preview the profile on a review branch in GitHub’s light and dark themes. Check a narrow viewport and confirm the heading, project names, and links remain readable. After an approved merge, check the public organization Overview.

Keep descriptions and flagship selection editorial. The profile uses relative asset paths and a three-column HTML table supported by GitHub’s Markdown renderer.

The public organization Discussions board uses `lunguini/.github` as its source. Edit `.github/DISCUSSION_TEMPLATE/general.yml` to update the General form. GitHub loads the form from the default branch. After publishing, open a new General discussion to check the form without submitting a post.
