# vyhovskyi.blog

Personal blog of Liubomyr Vyhovskyi, built with [Astro](https://astro.build).

- Posts live in `src/content/blog/*.md`. Set `draft: true` in a post's front matter to keep it out of the production build (drafts still show in `npm run dev`).
- Tags `engineering`, `ai`, `blockchain` and `quantum` are the four topic pillars (see `src/consts.ts`).

```sh
npm install
npm run dev      # http://localhost:4321
npm run build    # static site in dist/
```

## Workflow

Claude drafts each post as a pull request. Review it in the PR (the deploy preview shows the rendered page), fill in any `[bracketed]` notes, then merge to publish.
