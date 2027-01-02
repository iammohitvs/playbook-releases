<h1 align="center">What's the play?</h1>

<p align="center">
  <b>Playbook</b> is a to-do app for your Mac and your phone that gets your whole day down to one thing.<br>
  Do it, cross it off, ask for the next.
</p>

<p align="center">
  <a href="https://playbook.mohitvs.com"><b>Try it in your browser</b></a>
  &nbsp;◆&nbsp;
  <a href="https://github.com/iammohitvs/playbook-releases/releases/latest/download/Playbook.dmg"><b>Download for Mac</b></a>
  &nbsp;◆&nbsp;
  <a href="https://playbook.mohitvs.com/phone"><b>Put it on your phone</b></a>
</p>

<p align="center">
  <a href="https://playbook.mohitvs.com"><img src="images/tour.gif" alt="Today in each of Playbook's six themes, with one task on a poster at the top" width="100%"></a>
</p>

Most to-do apps are a pile. You open one, look at forty things, and close it again.

Playbook has already chosen. **First up** is one task on a poster: what matters most, then what is late, then what has a time. Everything else waits its turn.

## 1. Write it like you'd say it

Press <kbd>Q</kbd> and type. The date, the reminder, the priority and the category sort themselves out.

<p align="center">
  <img src="images/writing.jpg" alt="Writing 'Call Mum every Sunday at 5pm p2 #home', with the repeat, time, priority and category picked out" width="85%">
</p>

It also understands `dentist next Thursday at 3pm`, `bread out in 20 minutes` and `pay rent on the 1st of every month p1`.

## 2. Pick your playbook

Six notebooks, each by day and by night. Not six colours: each has its own lettering, marks, paper and icons. Press one to see the website wearing it.

| | |
|---|---|
| [**First Edition**](https://playbook.mohitvs.com/?theme=first-edition) | An old printed book, in brown leather |
| [**Composition**](https://playbook.mohitvs.com/?theme=composition) | A marbled school notebook, marked in red pencil |
| [**Field Book**](https://playbook.mohitvs.com/?theme=field-book) | A surveyor's pocket book, in kraft paper |
| [**Blueprint**](https://playbook.mohitvs.com/?theme=blueprint) | Drafting paper by day, a real blueprint at night |
| [**Game Plan**](https://playbook.mohitvs.com/?theme=game-plan) | A coach's whiteboard, and a chalkboard after dark |
| [**Washi**](https://playbook.mohitvs.com/?theme=washi) | A stitched Japanese notebook, with a seal for what's done |

## 3. See it your way

<table>
  <tr>
    <td width="50%"><img src="images/upcoming.jpg" alt="Upcoming, a week as a diary across two pages, in Washi at night"></td>
    <td width="50%"><img src="images/board.jpg" alt="The Board, with tickets in stages, in Game Plan"></td>
  </tr>
  <tr>
    <td align="center">Your week, as a diary</td>
    <td align="center">Everything, on a board</td>
  </tr>
</table>

Click a task and it opens beside the page, which makes room. Click another, and another. There is nothing to close in between.

<p align="center">
  <img src="images/beside.jpg" alt="Today in Field Book, with a task open beside it" width="85%">
</p>

## 4. Keep work out of the weekend

Make a **profile** for work, one for home, one for the band. Each has its own tasks, categories, board and theme, so a glance tells you which one you're in. Switch at the top right. You can have five, and reminders ring for all of them.

## 5. Bring the old pile along

Coming from Todoist, TickTick or anywhere else? **Settings** has a prompt for your own AI. Connect it to both apps, paste that, and it moves what you still have to do. It moves five first, so you can see how they came out, and your old app stays as it is.

## And the quiet parts

- **Nobody else can read it.** What you write is locked on your Mac or phone before it goes anywhere.
- **It works offline.** On a train, up a hill, in a bad hotel. It catches up later.
- **It speaks up on time.** A slip of paper in the corner, today in your menu bar, and a ring on your phone once you let it. Google Calendar too, if you like.
- **It brings your GitHub issues.** Attach one to a task and read it there, comments and all. It can only read issues, and never your code.
- **It takes orders from your AI.** Connect Claude and say "move everything from Friday to Monday".
- **It works from the terminal.** `playbook add "Pay rent tomorrow p1"`, `playbook today`, `playbook done rent`, and nearly everything else the app does.
- **It's free,** with no adverts.

## Getting your copy

### On your Mac

You need a Mac with an Apple chip (M1 or later), on macOS 13.3 or later.

1. [Download Playbook](https://github.com/iammohitvs/playbook-releases/releases/latest/download/Playbook.dmg), open the file, and drag Playbook onto **Applications**.
2. Open it. **Your Mac will refuse the first time.** That's expected: click **Done**, not *Move to Trash*.
3. Go to **System Settings**, then **Privacy & Security**, scroll down to **Security**, and click **Open Anyway**.
4. Sign in with Google or GitHub, and **save the recovery key** it gives you somewhere safe. It is what keeps your tasks private, and nobody can replace it.

After that, a dot on the gear says when there is a new version.

### On your phone

It is a web app, so there is no store. Open **[playbook-app.mohitvs.com](https://playbook-app.mohitvs.com)** on your phone, then:

- **iPhone or iPad:** in Safari, press **Share**, then **Add to Home Screen**.
- **Android:** press **Add Playbook**, or open your browser's menu and choose **Add to Home screen** or **Install**.

Open it from your home screen, and sign in the same way as on your Mac. It asks for your recovery key once. To have it ring for your reminders, press **Ring on this phone** in its Settings. [Every step, with a code to scan](https://playbook.mohitvs.com/phone).

<details>
<summary><b>Why does my Mac refuse it?</b></summary>
<br>

Apple only vouches for apps from developers who pay for a yearly membership, and Playbook doesn't have one yet. No **Open Anyway** button? It is only there for about an hour after you tried, so open Playbook again and go straight back.

Your Mac may also ask to let Playbook use your keychain, which is where your sign-in and recovery key are kept. Enter your Mac's password and click **Always Allow**. Playbook never sees that password.
</details>

<details>
<summary><b>Who can read my tasks, exactly?</b></summary>
<br>

Only you. Titles, notes, comments, and the names of your categories, stages and profiles are locked with a key that only your devices have. The server can still see dates, priorities, what is finished, which tasks share a profile, and who you are at Google or GitHub, because it needs them to keep your devices in step.

That changes only if you ask it to. If you connect an AI, the server unlocks your tasks, in every profile, while the AI is using them, and the company behind it sees what it reads. If you add a reminder to Google Calendar, that task's title goes to Google. You can undo both in Settings. GitHub issues go straight from GitHub to your Mac or phone, so the server never sees them. The [privacy policy](https://playbook.mohitvs.com/privacy) says the rest.
</details>

<details>
<summary><b>I use both Google and GitHub</b></summary>
<br>

Sign in with one, then connect the other in **Settings**, under **Accounts**. Do that before you ever sign in with it, or it starts a second playbook.
</details>

<details>
<summary><b>What if I lose my recovery key?</b></summary>
<br>

If Playbook is still on a Mac or phone of yours, Settings will show it to you again. If you have lost both the key and every device that has it, nobody can open your tasks.
</details>

<details>
<summary><b>How do I attach a GitHub issue?</b></summary>
<br>

Open a task and press **Attach an issue**. The first time, it asks you to connect GitHub and choose which repositories Playbook can see. Then search, or paste a link. Playbook can't change anything on GitHub, and pull requests aren't there yet.
</details>

<details>
<summary><b>How do I connect an AI?</b></summary>
<br>

In **Settings**, under **Connect an AI**, copy the address. Add it to your AI as a custom connector, sign in when your browser opens, then press **Allow** in Playbook. What it deletes can't be brought back, so read what it asks before you agree.
</details>

<details>
<summary><b>Can I keep work and home apart?</b></summary>
<br>

Yes, with profiles. Press the arrow beside your name at the top right, then **New profile**, and give it a name and a theme. Your accounts and settings are the same in all of them. You can move a task from one to another, and undo deleting a profile for a moment, in case you didn't mean it.

Update Playbook on all your Macs. One older than 0.5.7 only shows your first profile.
</details>

<details>
<summary><b>How do I move from Todoist or TickTick?</b></summary>
<br>

You need an AI that takes custom connectors, such as Claude. Connect it to Playbook as above, and to your old app too: Todoist and TickTick both have a connector. For any other app, export your tasks and give it the file. Then copy the prompt from **Settings**, under **Moving from another app**, and paste it.

Finished tasks and attached files stay behind. The company behind the AI sees the tasks it moves.
</details>

<details>
<summary><b>How do I use it from the terminal?</b></summary>
<br>

In **Settings**, under **The terminal**, press **Install the command**. Your Mac may ask for its password. Then:

```bash
playbook add "Pay rent tomorrow at 9am p1 #home"
playbook today
playbook list "#home p1"
playbook done rent
playbook help
```

Add `--json` to any of them for something a script can read. It talks to the app on your Mac, and opens it if it is closed, so it works offline and your tasks stay as private as they were.
</details>

<details>
<summary><b>Is there a phone app? Windows? Intel?</b></summary>
<br>

There is a phone app, for iPhone and Android: [here is how to get it](https://playbook.mohitvs.com/phone). It does all that the Mac does but the menu bar and the terminal. Windows and Intel Macs, not yet.
</details>

<details>
<summary><b>The keys worth learning</b></summary>
<br>

| Press | To |
|---|---|
| <kbd>Q</kbd> | Write a new task |
| <kbd>⌘</kbd> <kbd>Enter</kbd> | Add the one you are writing |
| <kbd>E</kbd> | Finish a task |
| <kbd>J</kbd> <kbd>K</kbd> | Move down and up |
| <kbd>1</kbd> to <kbd>4</kbd> | Set its priority |
| <kbd>G</kbd> then <kbd>T</kbd>, <kbd>U</kbd> or <kbd>B</kbd> | Go to Today, Upcoming or Board |
| <kbd>?</kbd> | See all of them |
</details>

More answers are on [the website](https://playbook.mohitvs.com/questions), and every change is in the [changelog](CHANGELOG.md). Something wrong, or an idea? [Tell me here](https://github.com/iammohitvs/playbook-releases/issues). Issues are public, so leave out anything private.

<p align="center">
  <img src="images/icon.png" alt="" width="80"><br>
  <i>The end. Now go and cross something off.</i>
</p>
