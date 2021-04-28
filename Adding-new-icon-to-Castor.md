Castor stores all icon assets in a separate repository, called castor-icons: https://github.com/onfido/castor-icons

Before contributing be sure to be familiarised with the process of making a change: https://github.com/onfido/castor-icons/blob/main/CONTRIBUTING.md

Some bits to note: Conventional Commits are used; VS Code is a recommended editor, that will have certain config enabled for this repo.

Our icons come from two sources - they can either be from open source library Boxicons, or custom ones.

To add a Boxicons icon, all you have to do is add a mapping (list is in alphabetical order) to src/icons.json file. Sometimes we use different naming, but in rare cases only.

You can get an example PR here: https://github.com/onfido/castor-icons/pull/181

To add a custom icon, first get if off Figma (be sure to download the 24x24 pixel SVG), then add to src/svg directory, and do similar mapping but to a local file instead.

Example PR here: https://github.com/onfido/castor-icons/pull/182

Please note that even not enforced, however recommended is to either add individual icons with separate PRs, or at least group the logical ones into groups.
This is because we do auto-generate a CHANGELOG based on commits.