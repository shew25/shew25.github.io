# Our Home

One website, one sign-in, six pages:

| Page | File | What it is |
|---|---|---|
| Homepage | `index.html` | The door to the other pages |
| Budget | `budget/index.html` | Spending, bills, plan, paybacks and recons |
| To-do list | `todo/index.html` | Shared tasks and checklists |
| Calendar | `calendar/index.html` | Opens from the date icon at the top right of the homepage. Shared events, with bills, paydays, tasks and Philippine holidays shown in place |
| Grocery checklist | `grocery/index.html` | Shared shopping list, sorted by store section, with one-tap "Buy again" |
| Baby prep | `baby/index.html` | Due date, checkups, things to buy and the hospital bag |

`config.js`, `fonts`, `icons` and `sw.js` (which keeps every page opening offline) are shared. To add a page, make its folder, add a line to `PAGES` in `index.html` and add the folder to `SHELL` in `sw.js`.

* Homepage numbers: the homepage opens each page unseen, so every page syncs by itself and the numbers stay current while you look.
* Backups (homepage): each phone keeps up to 20 automatic backups of every page, and "Save a backup file" puts everything in one file. You choose which pages to bring back. The sign-in is never in a backup.
* New versions: after an upload, open pages show "A new version is ready". For that to work, change `CACHE` in `sw.js` and `VERSION` in every page to the same new number.

# Budget
* Month summary: on Home near the end and start of a month, and as a link the rest of the time.

Replaces Budget Log at the same web address. Your logged entries, sign-in and sync carry over. No new cost, no Firebase changes.

## Install
1. On both phones, in the current app: Settings > Download backup (JSON). Check that it says "Synced".
2. In your GitHub repository, upload everything in this folder: `index.html`, `sw.js`, `manifest.webmanifest`, and the `budget`, `todo`, `calendar`, `grocery`, `baby`, `icons` and `fonts` folders.
   **Keep the `config.js` you already have.** It is left out of this folder on purpose.
3. Wait a minute or two, then close and reopen the app twice on each phone.
4. One of you taps "Set up my budget". The other phone gets the plan through sync.

To go back, upload the old `index.html` and `sw.js` again. Your entries stay.

## How the numbers work
* The budget runs by calendar month. Paydays set when salaries are expected.
* Left to spend = money in, minus bills and savings (paid or still due), minus everything else logged. Pay you haven't logged yet is counted as expected.
* Amounts in the plan are per month.
* A payment is matched to the nearest due date, so paying early or late ticks the right month.
* Pay dated up to 3 days after payday still counts for that payday.
* Paying back: anything "Paid by" a person is owed to them by the shared account until you mark it under "To pay back". Money in that "went to" a person is taken off what they are owed. Paying back is not a new expense.
* "Money you have now" is the shared account less what it still has to pay back.
* It starts from the shared account amount you typed in, plus or minus what is logged after that. Entries dated before that day don't change it.
* Theme (homepage, or Settings in the budget): Mint or a shade of pink, and light or dark, for every page. Each phone keeps its own.
* Tapping an entry only shows it. Tap Edit to change it. A change to the amount, date or payer is confirmed, and Undo is offered for 10 seconds after saving or deleting.
* Calendar: a separate page. Events sync like tasks do. Bills, paydays and tasks are read from the other pages and never changed from here. Type "Dentist Jan 5 2pm" to add an event. The 2027 holidays follow Proclamation 1427; other years show the ones fixed by law, and `HOLX` in `calendar/index.html` is where to add extra ones. It cannot send alerts, so an event can be handed to Google Calendar for that.
* Baby prep: a separate page that syncs the same way. The week is counted back from the due date (40 weeks). Checkups and the due date also show in the calendar. The ideas are only suggestions and are added when tapped. "Bring in a list" reads a small JSON file: `{"baby":1,"items":[{"k":"buy","name":"Bibs","qty":"4-8","cat":"Feeding"}]}`.
* Grocery checklist: a separate page that syncs the same way as the to-do list. Type several items at once with commas, with or without amounts ("2 kg rice, eggs, milk"). "Done shopping" clears the cart and keeps the items under "Buy again".
* To-do list: a separate page with its own storage on the phone. It syncs through the same `log` collection (one record per task), so the Firebase rules stay the same. "Save a copy" and "Bring in a list" use a small JSON file. Tasks can be dragged by the handle on the right; in All days, dropping one under another day moves it there.
* Paying back any amount: under To pay back, choose "Type an amount". It covers the oldest purchases first, and what is left over counts toward the next ones.
* Balances (Plan): savings and investments show what is in them and an optional goal. A bill with "Payments left" is a loan and shows what is left. Both move with what you log.
* Receivable (+, Borrow, "Receivable from"): someone takes money out of the shared account. It is not spending. It lowers the shared account and comes off what that person is owed until you settle.
* Payable (+, Borrow, "Payable to"): the other direction. Someone puts their own money into the shared account, and it is added to what you have to pay back. It is not income. Anyone can be named, not only the people in Settings. If they bought something instead, log it as Spent and choose them under Paid by.
* Cash recon: type what each account really has. The app takes the last count, adds what was logged since, and shows the difference. Adding a missing entry later updates it.
* Leftover money is not added to the next month's "left to spend". It shows in "Money you have now".
