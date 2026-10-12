# Organizing projects and papers

Keep **Papers** as the publication list. **Projects** groups research and personal work, regardless of whether it has led to a paper.

## A project with its own story

Create `content/projects/<name>/index.md`. Set `projectGroup: research` or `projectGroup: personal` in its front matter. Use a short `summary`; optionally add `projectStatus` and a `cover` image. Projects without a recognized group appear under **Other projects** so they do not disappear.

The project archetype provides a starting point:

```sh
hugo new content projects/my-project/index.md --kind projects
```

Remove `draft: true` when ready to publish. Use the body for demos, design decisions, progress, or personal notes. Link to the paper from that page if there is one.

## A paper that already covers the project

Add these fields to the existing paper's front matter:

```yaml
projectGroup: research
projectTitle: "A short project title"
```

This adds an entry to the Projects overview that links directly to the paper page. The original title and venue remain in the Papers listing. No second page is needed.

If you later create a dedicated project page for that work, remove `projectGroup` and `projectTitle` from the paper to avoid listing the same work twice. Link the two pages from their content instead.

The grouped layout and compact rows apply only to the Projects overview. Research and personal groups appear only when they contain entries.

Each group initially shows its five newest entries. When there are more, **Show more** expands the remaining entries in that group; **Show less** collapses them again. The number next to the group heading counts all its entries, including collapsed ones. Groups with five or fewer entries have no expansion control. This works without JavaScript.
