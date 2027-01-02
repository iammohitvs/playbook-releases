# Changelog

What changed in each version of Playbook, newest first.

## 0.5.8 - 2027-01-02

### New

- Click Playbook at the top left to go to Today.

### Fixed

- Signing out isn't undone by a recovery key that is saved at the same moment.
- If something can't be saved to your Mac, it is saved along with your next change, so nothing is
  missing after a restart.
- If your tasks can't be opened, Playbook says so and you can try again. It was a blank page before.
- It says Synced only once the server has answered.
- A change to a task that was deleted on another device says so, rather than vanishing.
- Something else no longer jumps ahead when you add a task.
- Long comments wrap.

### Changed

- If a version is ever too old to sync, it says Update needed, and keeps your changes until then.
- Choose light or dark in Settings with the arrow keys.

## 0.5.7 - 2026-12-27

### New

- Profiles, to keep work, home and trips apart. Each has its own tasks, categories and stages, and
  you switch between them at the top right. Each has its own theme too, so you can tell which one is
  open. Make up to five, each with a name of its own,
  rename them, and delete one with a moment to undo it. What you have now is in your first.
- Move a task to another profile from the task itself. It leaves its category and stage behind.
- Reminders ring for every profile and say which one they are from. Your year counts them all.
- An AI you connect can use every profile, and so can the playbook command: type
  playbook help profile.

### Changed

- Clear everything clears every profile. The profiles themselves stay.
- In a small window your name at the top gets shorter instead of disappearing.
- Update Playbook on all your Macs. One that is older shows only your first profile until then.

## 0.5.6 - 2026-12-26

### New

- Use Playbook from the terminal. Type playbook add "Pay rent tomorrow p1" to add a task. Other
  commands list, edit, finish and delete tasks, and look after subtasks, comments, reminders,
  categories and stages. Install it in Settings, under The terminal, then type playbook help.
- Bring your tasks over from Todoist, TickTick or another app. Settings has a prompt to give your
  own AI, which moves them for you. The tour asks new people if they want to see it.

### Changed

- A task opens beside the page and not over it, so you can click through one after another. The
  page makes room, and you can still drag, tick and write while one is open. New tasks,
  categories and GitHub issues open there too. Escape or the X closes it.
- A new task you haven't finished is kept if you click on something else.
- An AI you connect can look for tasks by priority, and see all of a long list.

## 0.5.5 - 2026-12-26

### New

- Attach GitHub issues to a task, and read them without leaving Playbook. Search for one or paste
  its link, and it opens down the side of the window in your theme, with its comments. Connect
  GitHub in Settings, where you choose which repositories Playbook can see. It can only read
  issues, and only your Mac ever sees them.

### Changed

- A category with years of finished tasks opens quickly. It lists the newest 25, with a button
  to show more, as the boards do.

### Fixed

- Showing more finished tasks with the keyboard moves on to them, rather than back to the top.

## 0.5.4 - 2026-12-24

### New

- Four more themes, each light and dark, and each with its own opening book. Choose them in
  Settings, under Appearance.
- Composition is a marbled school notebook, marked in red pencil.
- Field Book is a surveyor's pocket book in kraft paper.
- Blueprint is a drawing pad by day and a real blueprint at night.
- Washi is a stitched Japanese notebook.

### Fixed

- In Game Plan, the name at the top no longer crowds the icons in a small window made bigger.

## 0.5.3 - 2026-12-24

### New

- Themes. Game Plan turns Playbook into a coach's whiteboard, and a chalkboard at night. Choose
  it in Settings, under Appearance, for light, dark or both. It follows you to your other Macs.
- A connected AI can put reminders in Google Calendar and take them out, and look up what you
  finished and when.

### Changed

- Pressing the Google Calendar icon tells you once the reminder is really there, or that it
  was taken out. If Google can't be reached, it says that it will be done later.

## 0.5.2 - 2026-12-24

### New

- Sign in with Google, or with GitHub as before.
- Connect Google and GitHub to the same playbook: in Settings, under Accounts. Then either
  one opens it. Do this before signing in with the other, or that starts a new playbook.
- Connecting an AI lets you choose between them too.
- Put reminders in Google Calendar, so your phone can tell you as well. Press the calendar
  beside a reminder. Connect it once in Settings, and it works on all your Macs.
- Finish everything for a day, and there is confetti.
- See finished tasks on the board and on All categories: tick Show completed tasks, at the
  top right.

### Changed

- Settings shows your accounts near the top, and Sign out is there too.

### Fixed

- A page always opens at its top, however far down the last one was scrolled.
- "Every night at 10", "at 8 tonight" and "tomorrow evening at 6" mean what they say, and
  "2-4pm" and "Friday 15th" are understood.
- A task's time is its earliest reminder that day, so removing it never removes another.
- Changes waiting to be sent are safe even if Playbook's host is having trouble.
- Finishing an old repeating task again doesn't start it a second time.
- Undoing a subtask made into a task no longer leaves a copy on your other Macs.

## 0.5.1 - 2026-12-23

### New

- See all your categories side by side, like the board: press All categories, to the left
  of your categories. Drag tasks between them, or onto each other to make subtasks.
- Many more colours for categories: 24 instead of 9.
- When every task on the board has a stage, No stage folds away to a slim strip. Drop a
  task on it to take it out of its stage.

### Changed

- The top bar is neater, with everything in line and evenly spaced. A small diamond by
  your name means everything is synced.
- A connected AI never sees what you have deleted, and can't bring it back.

### Fixed

- Command and Enter adds a task from anywhere in its window, not only while you are typing.
- The board no longer jumps sideways now and then while you drag a task.
- Playbook's name no longer crowds the window's buttons when you make everything smaller.

## 0.5.0 - 2026-12-23

### New

- Connect an AI: let Claude, or another AI that can add custom connectors, look after
  your tasks. It can find, add, change and finish them, and look after subtasks,
  reminders, categories and stages. Settings has the address to give it.
- Nothing connects until you press Allow in Playbook, and you can disconnect an AI in
  Settings at any time. It can't clear everything, or change your settings or account.
- Your tasks stay encrypted. While a connected AI is using them, Playbook's server
  unlocks them to answer it, and the AI's company sees what it reads.

## 0.4.3 - 2026-12-23

### New

- Start afresh: Settings has a button that clears every task, category and stage at
  once. It asks first, as you can't undo it.

### Changed

- Playbook's code has been rewritten in TypeScript, which catches more mistakes before
  they reach you. Everything looks and works as it did.

## 0.4.2 - 2026-12-23

### New

- Drop a task on another on the board to make it a subtask, or pull a subtask out to
  make it a task. Its notes, date and comments are kept, and you can undo it.
- See your year: press your name for a map of how many tasks you finished each day.
- New here? Playbook shows you around, with a few example tasks to try things on.
  Settings has a button to see the tour again.

### Changed

- The board's sections are now called stages.
- Syncing is quicker for people with a lot of tasks.

## 0.4.1 - 2026-12-23

### Changed

- When something is missing or mistyped, Playbook says so right beside it.

### Fixed

- Dragging the mouse over the app no longer selects its text.
- If one task can't be read, the rest of your playbook still opens, and Playbook fetches
  that task again.
- Changes made offline just before an update are always sent afterwards.

## 0.4.0 - 2026-12-22

### New

- A new design throughout. Today, Upcoming and Board are tabs along the top, with
  your categories in a row beneath them.
- Today starts with one thing: First up. Finish it, put it off until tomorrow, or ask
  for something else.
- Upcoming is a diary across two pages, and changing week turns the page. All seven
  days are always in view, and a very full day opens on the facing page.
- The board has tickets, and each category has a page in its own colour.
- Settings has a page of its own.

### Changed

- The sidebar has gone, and so has its shortcut, M.
- The menu bar list and reminders have the new look.

## 0.3.3 - 2026-12-22

### Fixed

- Looking for updates works on networks that can't reach all of GitHub.

## 0.3.2 - 2026-12-22

### New

- Today's tasks in the menu bar. Click the Playbook icon at the top of your screen to
  see what is due today and tick it off, without opening the app.
- From 0.3.1: make everything bigger or smaller with ⌘ and plus or minus.

### Fixed

- Reminders with more to show no longer drift up the screen.

## 0.3.1 - 2026-12-22

### New

- Make everything bigger or smaller with ⌘ and plus or minus. ⌘0 goes back to
  normal, and Playbook remembers the size.

## 0.3.0 - 2026-12-22

### New

- Only you can read what you write. Titles, notes, comments, and the names of
  categories and sections are locked on your Mac before they are sent anywhere.
- A recovery key, which opens your tasks on another Mac. Save it somewhere safe: if
  you lose it and your Mac, nobody can get your tasks back. Settings can show it
  again.

### Changed

- Once you have a recovery key, older versions of Playbook stop syncing until they
  are updated. Nothing in them is lost.

## 0.2.0 - 2026-12-22

### New

- Settings, from the gear at the bottom of the sidebar or with ⌘ and comma.
- Playbook now updates itself. A dot on the gear means a new version is ready, and
  Settings shows what is in it.
- Appearance can go back to matching your Mac.

### Changed

- Signing out has moved into Settings.

## 0.1.0 - 2026-12-22

### New

- The first version: Today, Upcoming and a board with your own sections.
- Tasks written in plain English, with dates, times, repeats, priorities and
  categories picked out as you type.
- Subtasks, notes, comments and reminders.
- Works offline, and catches up when you are connected again.
- Light and dark, and keyboard shortcuts.
