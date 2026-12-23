# My planner

A personal daily to-do planner that runs as a single web page. Each working day holds its tasks, and each task has its own category, color, people, subtasks, and one or more time slots.

It is built for one person's private use. The site is hosted on GitHub Pages, and tasks are stored in Firebase, so only the owner's Google account can open them.

## Features

### Planner

- **Day, week, and month views.** The current week opens by default. Use ‹ › to move, "Today" to come back, or click the date to pick any day from a calendar.
- **Working days only.** Every view shows Sunday to Thursday automatically, with the day name and the date as day/month/year.
- **Categories with colors.** Each task has a category dropdown, and the task takes that category's color.
- **People.** Categories such as Meeting and Pair programming have a "With" column. Add one person, several, or a group such as "Tech team". Names you've used before are suggested.
- **Subtasks.** Any task can have its own list of subtasks, each with a checkbox.
- **More than one time per task.** A task that is interrupted or split, for example by a prayer break, can have several start and end times.
- **12-hour times.** Type a time loosely, such as `230` or `9`. Without AM or PM, the planner picks the reading that comes after the start time, so `9` after a 6:00 PM start becomes 9:00 PM.
- **Automatic sorting.** Tasks in each day are ordered by their first start time. Tasks with no time go last.
- **Automatic stand-up.** Every Sunday, Tuesday, and Thursday starts with a stand-up from 11:30 AM to 12:00 PM.
- **Checkboxes.** Tick a task or subtask to mark it done.
- **Drag to move.** Drag a task by its handle to another day, or onto the "Task bank" tab.
- **Right-click menu.** Right-click a task, or use its ⋯ button, to add a time, add a subtask, move it to the Task bank, or delete it.
- **Wrapping text.** Long task names wrap onto more lines.

### Filters

- **Hide done tasks.** Hides finished tasks and finished subtasks.
- **By category.** Click one or more category chips to show only those categories.
- Days with nothing left to show are hidden while a filter is on.

### Task bank

- A second page for tasks without a date, with category, people, task, and subtasks.
- "Move to date" opens a calendar. The task joins that day in the planner.
- Tasks go back to the bank from the planner's right-click menu, or by dragging them onto the tab. Their times are cleared, since the bank has no times.

### Export to Excel

- Downloads the day, week, or month you are looking at, or the whole schedule, as a colored `.xlsx` file.
- Includes the category, people, task, all its times, subtasks, and whether each is done.

### Categories

- Add, rename, recolor, or delete categories from "Edit categories", and choose which ones have a "With" column.
- A new category gets a color that is different from the ones already in use.

## Default categories

| Category | Used for | With people |
|---|---|---|
| Meeting | Team and planning meetings | Yes |
| Pair programming | Working sessions with a teammate | Yes |
| Learning | Tutorials, reading, and learning new things | No |
| Technical task | Hands-on development work | No |
| Stand-up | The recurring stand-up, added automatically | No |

## How it works

The whole app is one file, `index.html`, with no build step.

- **Hosting:** GitHub Pages serves the file.
- **Sign-in:** Firebase Authentication with Google.
- **Storage:** Cloud Firestore, under the signed-in user:
  - `days/{date}`: one document per day with its tasks.
  - `meta/bank`: the Task bank.
  - `meta/settings`: categories and saved people.
- **Excel export:** the ExcelJS library, loaded only when the export button is clicked.

If the Firebase config in `index.html` is left empty, the planner runs in local mode and saves in the browser only.

## Privacy

The Firebase config inside `index.html` is not a secret. It only identifies the Firebase project, and every browser that opens the site receives it.

The tasks are protected by the Firestore security rules, which allow reading and writing only for the owner's Google account. Anyone else can reach the sign-in screen but cannot see or change any data.

## Using this for yourself

1. Copy `index.html` into your own repository.
2. Create a Firebase project on the free Spark plan.
3. Create a Firestore database in production mode.
4. Enable Google under Authentication > Sign-in method.
5. Register a web app in the project and replace the `firebaseConfig` values near the top of the script in `index.html` with your own.
6. Publish these Firestore rules, with your own email address:

   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /users/{uid}/{document=**} {
         allow read, write: if request.auth != null
           && request.auth.uid == uid
           && request.auth.token.email == "YOUR_EMAIL@gmail.com";
       }
     }
   }
   ```

7. Enable GitHub Pages for the repository (Settings > Pages > Deploy from a branch).
8. Add your `username.github.io` address under Authentication > Settings > Authorized domains.

## Changing the defaults

These settings are constants near the top of the script in `index.html`:

| Constant | What it controls |
|---|---|
| `START_DATE` | Stand-ups are only added automatically from this date on |
| `WORKDAYS` | Which days of the week are shown (0 is Sunday) |
| `STANDUP` | The stand-up's days, start time, end time, and text |
| `DEFAULT_CATEGORIES` | The categories, colors, and "with" setting a new planner starts with |
| `DEFAULT_PEOPLE` | The names suggested in the "With" column at the start |
