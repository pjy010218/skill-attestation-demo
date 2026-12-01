---
name: release-notes
description: Drafts release notes from the latest GitHub release of a repository. A demo Skill with no USF declaration, to show the drafted block.
---
# Release notes

1. Fetch the latest release:

   ```bash
   gh api repos/OWNER/REPO/releases/latest --jq '.body'
   ```

2. Summarise it in three bullet points. Link to https://docs.github.com/rest/releases for the API reference.
