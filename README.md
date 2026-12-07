# UniPath

UniPath is a React + Vite prototype that helps international students at UT Dallas find official university resources, organize a personal transition checklist, and manage a larger transition roadmap with a shared calendar.

**Live prototype:** https://international-student-hub-sand.vercel.app/  
**GitHub:** https://github.com/JacobSanders485/International-Student-Hub

## Requirements

- Node.js 20 or later (Node.js 22 recommended)
- npm
- A modern browser (Chrome, Edge, Firefox, or Safari)

## Run locally

1. Download or clone the repository.
2. Open the project folder in a terminal.
3. Install dependencies:

   ```bash
   npm install
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open the local URL printed by Vite (normally http://localhost:5173).

To create and preview a production build:

```bash
npm run build
npm run preview
```

## Main features

- **Find Help:** Search and filter university resources by topic, open official links, and save useful resources.
- **My Checklist:** Track individual action items, mark tasks complete, edit due dates, and add or remove custom tasks. When a matching plan exists, assign each task to a roadmap milestone and filter the checklist by milestone.
- **My Plan:** Organize a larger transition into milestones. Each milestone shows its related action-item progress and links directly to those checklist tasks; the plan and checklist work together rather than duplicating two separate lists.
- **Calendar:** View dated checklist tasks and roadmap milestones together. Selecting an item opens its corresponding task or milestone.
- **Dashboard and notifications:** Review progress, upcoming deadlines, and overdue tasks.
- **Additional resources:** Browse events, transportation, community, and student services.

## Demo account

Create an account from the sign-in page using a name, email, and password of at least four characters. You can then sign in with those credentials in the same browser.

**Important prototype limitations:** Accounts, passwords, saved resources, checklists, and plans are stored in the browser's `localStorage`. This is not secure production authentication. Data is specific to the browser and device and is not synchronized across devices. Clearing browser storage removes the locally saved data. Do not use a real or reused password, and do not enter sensitive immigration or identity information.

## Planning and information disclaimer

UniPath provides organizational prompts and links to university resources. Generated tasks and milestones are illustrative planning suggestions, not official immigration requirements, legal advice, or guaranteed deadlines. Immigration and university requirements can change and depend on individual circumstances. Verify current information with UT Dallas ISSO (International Students and Scholars Office) and the appropriate university office.

## Deployment

The project is configured for Vercel's standard Vite deployment. Connect the GitHub repository to Vercel, use the project root as the root directory, and use the default build command `npm run build` with output directory `dist`. Commits to the configured production branch trigger deployments automatically when Git integration is enabled.

## Multiple transition plans

UniPath supports multiple independent transition plans. Open **My Plans** to create a new plan, switch between saved plans, or delete a plan. Each plan stores its own roadmap milestones, checklist tasks, target dates, and completion progress. Switching plans restores that plan's checklist and roadmap together.

Each plan starts with suggested milestones and checklist tasks. You can customize the baseline by adding or removing milestones and tasks, editing dates and descriptions, marking items complete, and assigning checklist tasks to a milestone (or leaving them unassigned). Removing a milestone unassigns its related tasks rather than deleting them.

Existing single-plan data is migrated into a plan the first time the updated app loads for that account. As before, this is a browser-local prototype: plans are stored in localStorage and do not sync across browsers or devices.
