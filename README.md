<p align="center">
  <img src="images/banner.svg" alt="Playbook" width="100%">
</p>

<h3 align="center">A to-do app for your Mac that looks like an old printed book.</h3>

<p align="center">
  Write down what needs doing, see what today holds, and cross it off.
</p>

<p align="center">
  <a href="https://github.com/iammohitvs/playbook-releases/releases/latest/download/Playbook.dmg"><b>Download for Mac</b></a>
  &nbsp;◆&nbsp;
  <a href="https://playbook.mohitvs.com">Website</a>
  &nbsp;◆&nbsp;
  <a href="https://github.com/iammohitvs/playbook-releases/releases">All versions</a>
</p>

<p align="center">
  <img src="images/today.jpg" alt="The Today page, with overdue tasks, tasks due today and what is coming up" width="90%">
</p>

<p align="center">◆ &nbsp; ◇ &nbsp; ◆</p>

## Chapter One: Getting your copy

You need a Mac with an Apple chip (M1 or later) on macOS 13.3 or later, and a GitHub account to sign in with.

1. [Download Playbook](https://github.com/iammohitvs/playbook-releases/releases/latest/download/Playbook.dmg) and open the file.
2. Drag **Playbook** onto **Applications**.
3. Open Playbook from your Applications folder. **Your Mac will refuse the first time.** That is expected, and the next part gets you past it.

### Opening it the first time

Apple checks apps from developers who pay for a yearly membership. Playbook doesn't have one yet, so your Mac can't tell who made it and asks you to decide.

1. When the warning appears, click **Done**. Don't choose *Move to Trash*.
2. Open **System Settings** and click **Privacy & Security** in the sidebar.
3. Scroll down to **Security**, near the bottom. You will see a line saying Playbook was blocked.
4. Click **Open Anyway**, then confirm with your password or Touch ID.

You only do this once for each version you install.

> **No "Open Anyway" button?** It only shows up after your Mac has refused to open Playbook, and goes away after about an hour. Try to open Playbook again, then go straight back to that page.

### Signing in

Click to sign in and your browser opens GitHub. Approve it, then go back to Playbook. It only sees your public GitHub details, never your code.

If your Mac then asks to let Playbook use your keychain, enter your Mac's password and click **Always Allow**. That is how it remembers you. [More about this](#questions).

<p align="center">◆ &nbsp; ◇ &nbsp; ◆</p>

## Chapter Two: Writing things down

Press <kbd>Q</kbd> anywhere and write the way you would say it. Playbook picks out the date, the priority and the category as you type.

<p align="center">
  <img src="images/writing.jpg" alt="Writing 'Call Mum every Sunday at 5pm p2 #home', with the date, priority and category picked out" width="70%">
</p>

| Write this | And you get |
|---|---|
| `Dentist next Thursday at 3pm` | A date, and a reminder at 3pm |
| `Take the bread out in 20 minutes` | A reminder in 20 minutes |
| `Standup every weekday at 9am` | A task that comes back each weekday |
| `Pay rent on the 1st of every month p1` | A monthly task, top priority |
| `Water the plants every 3 days after I finish` | The next one counts from when you did it |
| `Finish essay tomorrow #reading` | Filed under your Reading category |

`p1` is the most important and `p4` the least. If a phrase was only meant as words, click **Keep as words**.

Tasks can also have notes, comments, and smaller steps to tick off one at a time.

<p align="center">◆ &nbsp; ◇ &nbsp; ◆</p>

## Chapter Three: Finding your place

- **Today** shows what is due, what is overdue, and what is coming up.
- **Upcoming** lays out a week at a time. Drag a task to another day to move it.
- **Board** has columns that you name yourself, such as *Next up* or *Doing*. Drag tasks between them.
- **Categories** are coloured ribbons for the parts of your life, such as Home or Work.

<p align="center">
  <img src="images/board.jpg" alt="The Board, with tasks sorted into sections" width="90%">
</p>

At night, the moon at the bottom of the sidebar turns the pages dark.

<p align="center">◆ &nbsp; ◇ &nbsp; ◆</p>

## Chapter Four: Being reminded

When a reminder is due, a slip of paper slides into the corner of your screen. Choose **Done**, **Later** (it comes back in ten minutes) or **Open**.

Closing Playbook's window is fine, because it keeps running quietly. If you *quit* it, reminders wait until you open it again.

## Chapter Five: Away from the internet

Playbook works offline. Everything is saved on your Mac first, and catches up by itself once you are connected again.

<p align="center">◆ &nbsp; ◇ &nbsp; ◆</p>

## Shortcuts worth learning

| Press | To |
|---|---|
| <kbd>Q</kbd> | Write a new task |
| <kbd>G</kbd> then <kbd>T</kbd>, <kbd>U</kbd> or <kbd>B</kbd> | Go to Today, Upcoming or Board |
| <kbd>J</kbd> and <kbd>K</kbd> | Move down and up |
| <kbd>Enter</kbd> | Open a task |
| <kbd>E</kbd> | Finish a task |
| <kbd>1</kbd> to <kbd>4</kbd> | Set its priority |
| <kbd>?</kbd> | See all of them |

<p align="center">◆ &nbsp; ◇ &nbsp; ◆</p>

## Questions

**How do I update?**
Playbook looks for new versions by itself. When there is one, the gear at the bottom of the sidebar gets a dot. Click it to see what's new, then choose **Update and restart**. Your tasks stay, and your Mac may ask to let Playbook use your keychain (see below). Every change is listed in the [changelog](CHANGELOG.md).

If you have version 0.1.0, which has no gear, do it by hand once: quit Playbook, download the newest version, and drag it into Applications, replacing the old one.

**Why does it want to use my keychain?**
The keychain is where your Mac keeps passwords safe, and Playbook keeps your sign-in there. A first installation usually doesn't ask. After an update, or if you have had Playbook before, your Mac may ask whether the new copy can use the old one's sign-in. If the message names Playbook and `com.playbook.desktop`, enter your Mac's password and click **Always Allow**. Playbook never sees that password.

**Where are my tasks kept?**
On your Mac, and on Playbook's server so they are there when you sign in on another Mac. They aren't shown to other people who use Playbook. They also aren't end-to-end encrypted, so don't keep passwords in them.

**What happens to tasks I delete?**
They disappear from the app, but a hidden copy stays on the server.

**How do I remove Playbook?**
Quit it and drag it from Applications to the Trash.

**Is there a phone app, or one for Windows or Intel Macs?**
Not yet.

**Something is wrong, or I have an idea.**
[Tell me about it here](https://github.com/iammohitvs/playbook-releases/issues). Issues are public, so leave out anything private.

<p align="center">
  <img src="images/icon.png" alt="" width="96"><br>
  <i>The end. Now go and cross something off.</i>
</p>
