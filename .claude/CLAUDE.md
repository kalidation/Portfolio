# Portfolio

## Design system

New components and options come from the design system `@kalidation/react` (Kali-UI). It is not installed in this app yet: the rule below applies to what a new feature needs, not to the components that already exist here.

### When the design system is missing something

If a feature needs a component or an option that does not exist, or hits a bug in the design system, do not work around it: no local copy, no style override, no other library. Open an issue in `kalidation/Kali-Ui` instead:

1. Look for an issue about it first, open or closed: `gh api -X GET search/issues -f q='repo:kalidation/Kali-Ui is:issue <component>' --jq '.items[] | "#\(.number) \(.state) \(.title)"'`. If one is open, use it and do not open another. If one is closed as done, a newer version of `@kalidation/react` may already have it: tell the owner to update the package.
2. Otherwise write it with the board's template, one issue per component, in English. Read the template at each request, so it is always the current one:

   ```bash
   gh api repos/kalidation/Kali-Ui/contents/.claude/skills/board/templates/<type>.md -H "Accept: application/vnd.github.raw"
   ```

   | Need                      | `<type>`    | Title                      | Label          |
   | ------------------------- | ----------- | -------------------------- | -------------- |
   | New component             | `component` | `Add the <Name> component` | `developement` |
   | New option on a component | `update`    | `Add <option> to <Name>`   | `developement` |
   | Bug                       | `bug`       | `Fix <problem> in <Name>`  | `bug`          |

3. Fill the template and change nothing else: keep every heading and every checkbox, unticked.
   - `{{context}}`: what this app is building, why it needs it and what is blocked. For a bug, what happens.
   - `{{decisions}}`: what the owner already decided, or `None yet.`
   - `{{source}}`: `Asked by <this app> on <date>.`
   - A sentence of the template that says what to write (as in "Expected, and where" for a bug) is replaced by that text, with the installed version of `@kalidation/react`.

4. Create the issue with the label of the table and `design-system`:

   ```bash
   gh api repos/kalidation/Kali-Ui/issues --method POST \
     -f title="<title>" \
     -f "labels[]=<label>" -f "labels[]=design-system" -f "assignees[]=kalidation" \
     -F body=@- --jq .html_url <<'EOF'
   <the filled template>
   EOF
   ```

   Do not set a phase, a priority, a size or a board card: the owner does that in the design system.

5. Finish the parts of the feature that do not depend on it, leave the blocked part out, and give the owner the link to the issue. If the issue cannot be created (no access), give the owner its text instead.
