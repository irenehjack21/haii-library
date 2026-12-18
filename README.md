# HAII Library

A curated library of resources on Human-AI Interaction, behavioral psychology, and decision-making.

**Where Psychology meets Technology**

## How to add resources

1. Open `resources.json`
2. Add a new object to the array:

```json
{
  "id": 4,
  "title": "Your resource title",
  "url": "https://link-to-resource.com",
  "category": "Research|Article|Book|Video|Paper|Tool",
  "description": "Brief summary of what this is about",
  "notes": "Your personal notes and key takeaways",
  "dateAdded": "2026-09-25",
  "datePublished": "2024"
}
```

3. Save
4. Commit and push to GitHub
5. It auto-deploys to Vercel

## How to update the weekly digest

1. Open `hai-digest/digest.js` and update the `HAI_DIGEST` issue details (`weekOf`, `weekLabel`, `nextRun`, and `glance`).
2. Replace or edit the entries in `items`. Each story includes a category, short hook, title, summary, why it matters, source, date, and URL; `stat` and `statLabel` are optional.
3. Set `pick.id` to the `id` of one of the stories and update its `reason`.
4. Save and preview `weekly.html`. The Weekly page and its homepage link use this data automatically.
5. Commit and push to GitHub to publish the new issue.

The digest page is designed as readable story cards on desktop and a single-column layout on phones. The digest is currently a latest-issue page; updating the data replaces the previous issue.

## Deployment

Deploy to Vercel:
1. Push to GitHub
2. Go to vercel.com
3. Import your `haii-library` repo
4. It deploys automatically
5. Your site is live!

## Categories

- Research
- Article
- Book
- Video
- Paper
- Tool