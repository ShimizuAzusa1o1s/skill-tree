# Skill tree

The public part of my computer science study notes. The notes appear on my website at
<https://shimizuazusa1o1s.github.io/notes/skill-tree/>.

A command in the website repository generates `Areas/`, `Courses/`, `Notes/`, and
`Images/` from my Obsidian vault. Do not edit these folders by hand, because the next
export overwrites them.

## Layout

```
Areas/<Area>.md            One area of computer science
Courses/<Course>.md        One course, with its prerequisites
Notes/<Course>/<Skill>.md  One skill. Only a public note has text.
Images/<Course>/           Figures of the public notes
```

## Update

1. In Obsidian, add `publish: true` to the properties of a note that should be public.
2. In the website repository, run `npm run export:notes`.
3. Review the changes here with `git diff`, then commit and push.

A push to `main` runs `.github/workflows/notify-site.yml`. The workflow sends a
`repository_dispatch` event, and the website repository then rebuilds and deploys.

The workflow needs the secret `SITE_DISPATCH_TOKEN`. It is a fine-grained personal access
token with **Contents: Read and write** on `ShimizuAzusa1o1s.github.io` only.
