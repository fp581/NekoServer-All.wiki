# Roadmap

Where NekoServer is going, release by release. **2.0 is in final testing. Everything after it is a plan, not a promise:** the order is settled, the details are not, and what people run into once 2.0 is out may move things.

NekoServer has one aim through all of it: a home server that an ordinary family can own. That means it sets itself up, looks after itself, and tells you in plain words when it needs you.

## At a glance

| Release | What it is for | What a family gets | Where it stands |
| --- | --- | --- | --- |
| **2.0** | Two households backing each other up, adding apps later, and a server that holds on a bad day | Family Nest, the Add apps page, a reworked setup and dashboard | In final testing |
| **2.1** | The everyday jobs, without a terminal | A downloadable installer, a check before installing, remove an app, bring back one file, a report to send when asking for help, Immich 4 | Planned next |
| **2.2** | Drives | A drive for each app, replacing a drive, health checks, mirroring, encrypted backups, how long the space will last | Planned |
| **2.3** | Backups that reach further | "What would I lose today?", encrypted backup cards, cloud backup, a kinder Family Nest | Planned |
| **2.4** | Groundwork | Nothing new to see: each app described once, one queue for every job, a tested version list | Planned |
| **2.5** | More apps | Home Assistant, game streaming, the graphics card, names instead of port numbers | Planned |
| **2.6** | An account for each family member | One sign-in for all of a person's apps, private photos, invitations | Planned |
| **3.0** | Pro mode | Add any app and have the server look after it | Planned |
| **3.1** | Recovery tools | Boot from a stick and be guided through bringing the system back | Planned |
| **3.2** | The rescue USB drive | The stick rebuilds a destroyed system by itself | Planned |

Each release is built on the one before it, so a release starts only when the previous one is solid. The releases from 2.1 to 2.5 were first planned as one; they are five so that each is small enough to test well and each brings what people ran into in the one before.

## 2.0: Family Nest, Add apps and a dependable server

2.0 is a large step from 1.2.

**What is in it**

- **[Family Nest](Family-Nest).** Two households join each other's servers over a private Tailscale network and keep encrypted backups for each other. Each household gets a size-limited slot on the other's server. Files are encrypted before they leave, so the household that keeps them cannot browse or open them from its dashboard or its folders; its server does hold a key for removing old backups, so choose a household you trust. A backup cannot be deleted from the side that made it.
- **A shared family media library** between the two households, on its own identity, so access to it opens nothing else.
- **The Add apps page.** Add an app or an extra after setup, installed and connected to the other apps the way setup does it.
- **A reworked setup, dashboard and background jobs.**
- **A safe way up from 1.2.** The stable release 1.2.10 is the bridge: update to it first, then to 2.0.

**How it was made dependable**

The release candidates add no features. Their job is to make everything above hold on a bad day: a power cut during a backup, a drive that is unplugged, an update that fails.

- Nineteen rounds of bug hunting found and fixed more than 750 problems. Each fix has a test and a second review.
- The last round was done by running the server, not by reading its code: on two test machines, with real apps, real upgrades, power cuts, failed updates and two households backing up to each other. It found things the reading never did.
- Every release is installed, upgraded from three older versions and checked with the real apps on GitHub's machines before it is published.

**Done in the twelfth release candidate**

- **A security review.** Every dashboard route is checked for sign-in by a test, the libraries NekoServer depends on are audited, and security scanners run in the project's checks every week. It found no way in for someone without access, and its fixes are in rc.12. This was the project's own review, not a test by an outside firm.
- **A threat-model page**: [THREAT-MODEL.md](https://github.com/fp581/NekoServer-All/blob/beta/THREAT-MODEL.md) says what can be reached from where, where passwords live, which backups are encrypted, and what is not protected yet.

**What is left before 2.0.0**

- **A soak**: several days on test machines with every schedule sped up and every app in use.

2.0.0 is released when the soak passes, not on a date.

## 2.1: the everyday jobs, without a terminal

2.1 is the first release a family sees after 2.0. Its aim is that the most ordinary jobs no longer need a terminal. It is kept small on purpose.

- **A check before installing.** Before anything is changed, one page says what setup found: the Linux version, memory, drives and their room, the graphics chip, an existing Docker with apps of its own, ports already in use, the internet connection. It says what will work, what may not, and what setup is about to change.
- **A downloadable installer.** One file from the release page: download it, run it, and the setup window opens. The same thing is offered as a one-line command. Installing with `git clone` and `sudo bash install.sh` stays supported and tested for people who prefer it.
- **Remove an app from the dashboard.** A Remove button that takes the app away and keeps its data.
- **Look inside a backup and bring back one file.** On the Backups page, pick a past backup, browse its folders and press Bring back on one file or folder. The restore always goes into a new folder and never replaces anything.
- **Only the owner sees the dashboard.** A friend or relative with access to one app can no longer view the server's status, drives and backups.
- **The self-healing upgrade.** Today a failed upgrade puts the old release back. If that way back fails too, a person has to step in. In 2.1 the server recovers from that by itself.
- **Immich 4.** Immich's new major version, for new servers and, when the owner chooses it on the Updates page, for servers that run Immich 3 today. The step up changes Immich's database in a way that cannot be reversed, so a snapshot is taken first and a failed step brings the photos' database back from it.
- **A report to send when asking for help.** A button makes one file with what someone helping needs: the versions of NekoServer and the apps, the hardware, the drives, recent setup logs, failed checks and their reasons, and the last update and backup results. Passwords, keys, addresses and names are left out: only what is known to be safe goes in, and you see the contents before you share them.

## 2.2: drives

Everything about drives in one release, so that this code changes alone and is tested alone.

- **Drives per app, on the dashboard.** Each app's data gets its own controls: add a drive, replace a drive (the data moves across), and delete. Delete removes files, so it explains what will be lost twice: under the button, and again in the confirmation.
- **A guided "a drive is broken" page.** When a drive is gone for good, one page says which drive it is, what was on it, which backups exist, what will come back and what will not, and offers a button to prepare a new drive and start the restore.
- **Which drive failed, by name.** When a mirror loses a drive, the alert and the dashboard name the drive itself: its make, size and the serial number printed on its label, so you know which one to pull. The server remembers these while the mirror is healthy, because a dead drive can no longer be asked. Putting the new drive in and pressing one button to rebuild the mirror is already in 2.0. Where the server's drive bays have a locate light, the server finds that out by itself and the card gains a button that makes the failed drive's bay blink; on hardware without one, the button is not shown.
- **Drive health checks on a schedule, in plain words.** A monthly self-test of each drive. Warnings say what to do first: "check the cable" when only connection errors grow, "replace the drive" when the drive itself is failing.
- **Add protection to a single media drive.** Plug in a second disk, press a button, and films and backups survive one drive failing.
- **Setup prepares a brand-new empty drive itself**, so a beginner need not type a format command. It never offers a disk that holds files.
- **Encrypted backups on the media drive and the USB drive.** Today most of these copies can be read by anyone who holds the drive. In 2.2 they are encrypted. Day to day they open with the password you already use to sign in to the server. Underneath, they are locked with a key of their own, so changing your password does not touch older backups, and a recovery key you print once opens them when the password is forgotten or the server changes hands. Before this is released, a restore is proven on a clean computer without NekoServer.
- **How long the space will last.** The dashboard learns how fast each drive fills: "Your photo drive is 78% full; at this rate about five months are left", which apps grow fastest, and how much room the next backups and updates need.
- **Prepare the server for maintenance.** One button before you open the case: no new jobs start, running ones finish safely, downloads pause, the apps shut down cleanly, and the page says when it is safe to switch off. After the restart the server checks everything and carries on.

## 2.3: backups that reach further

- **"If my server died today, what would I lose?"** One page that answers it for each kind of data: when it was last backed up, when a restore of it was last proven, and how much would be lost. You pick what happened (the system disk died, the media drive died, the server was stolen, a file was deleted by mistake, both drives in the house are gone) and the page answers for that case. It is worked out from the backups that really exist, the restore tests that really passed and which drive each copy is on, never from what was only switched on.
- **Encrypted backup cards.** Today a [backup card](Backup-cards) is a plain copy that anyone holding it can read. In 2.3 a card is encrypted with a passphrase and can still be recovered without the server.
- **Off-site backup without a second household.** Family Nest sends encrypted backups to another family's NekoServer. 2.3 adds a cloud storage bucket as a second destination, with the same schedule and checks.
- **Family Nest, kinder to both households.** Both are told a day early when the next backup will not fit. When a slot is removed, the other household's dashboard and phone say so within minutes.
- **Alerts that are hard to miss.** The dashboard says plainly when a failed backup or a drive warning has no way to reach a phone.
- **A printable "if the server is lost" sheet.** One page for a drawer: where the backup password is kept, which backup drives and cards exist, and the first steps to take. It says where to find each secret and does not print the secrets themselves.

## 2.4: groundwork

A release with nothing new to see. It comes before any new app is added, because every app added before it makes this work bigger.

- **Each app described once.** Today one app is named in dozens of files. In 2.4 each app has one description that every part of the server reads. Users see nothing new, but every app added later, and pro mode, stand on it.
- **One queue for every job.** Backups, updates, upgrades and drive moves stand in one line with one set of rules. It stays fully automatic.
- **A tested version list.** Today each app follows its makers' newest release after a week's wait, with a snapshot first and an automatic undo if it does not come back healthy. In 2.4 a server only moves to app versions that the project has run together and seen working.
- **Three update channels.** Stable, the default, moves only to tested versions. Beta takes release candidates, for volunteers. Experimental follows the newest versions, with a plain warning.

## 2.5: more apps

- **Home Assistant** as an app, for smart-home devices: installed, updated with undo, backed up and shown on the dashboard like the others.
- **Game streaming to the living-room PC**, for playing games from a gaming PC on the TV. The server installs the receiving side and explains step by step how to set up the sending side on the gaming PC.
- **The graphics card, where there is one.** The built-in assistant and photo search use it, so they answer faster. A server without one keeps working as now.
- **Names instead of port numbers.** Each app gets a name on your private network, and a wizard shares it with family members and TVs.
- **Gentle app restarts and a memory warning.** Some apps slowly use more memory. High use alone is no reason to restart: databases, photo indexing and the assistant use a lot rightly. The server restarts an app only when the whole server has been short of memory for a while, that app is known to leak, and a quiet moment comes. It warns when memory runs short, and sets no hard limits, because those make apps crash.

## 2.6: an account for each family member

2.6 adds the one big feature that stands on the groundwork of 2.4. It may be split into two releases when its design is done.

### Family accounts with automatic sign-in

- Each family member has their own NekoServer account.
- Signing in as a member signs them into their own users in every app: their photos, their films, their files.
- When a member is created, they choose which apps their account covers. For each app the server either makes a new user or links an account they already have.

### Private photos and files

- A member's photos are private by default. A shared family album holds what they choose to show everyone.
- **The admin sees only what is shared with them.** No page, backup browser or assistant answer shows one member's private things to anyone else.
- These are two different promises, and the roadmap keeps them apart. The first is about what NekoServer shows: its pages never show one member's private things to another. It does not stop someone with full control of the server from reading the files on its drives. Only the stronger lock below does that.
- Each new member can choose a stronger lock: their private files are encrypted with a key only they hold, so even the server's owner cannot read them. The cost is stated before they choose: a forgotten password means those files are gone for good.

### Invitations

- The owner creates a family member, picks their apps, and gets an invitation that lasts a short time: a link or a code to scan.
- The person is led through it on their phone: a password, access from outside the house, the phone apps, their accounts, and automatic photo backup.
- The owner sees which steps are still open, never the person's passwords.

### If the owner is no longer there

A family server must outlive the person who set it up. The owner can prepare a second administrator, a printable guide for the family, the steps to hand the server over, and a plain list of which locked files nobody else will be able to open.

### Also in 2.6

- **One activity list with history**: what is running, what just finished, and older alerts.
- **Access to shared folders per person**: for example, a child can watch the films but not delete them.

## 3.0: pro mode

Until 3.0, NekoServer installs a fixed set of apps its own way. Pro mode opens it to any app, for people who want their own without giving up what the server does for them. It is a switch in settings, off by default, so the simple server stays simple.

**How an app is added.** With pro mode on, Add apps gains a card called "Add your own app" with three ways in:

1. **Search.** Type the app's name; NekoServer finds the project and what to install.
2. **Paste.** An image name or a compose file from the app's own page.
3. **Ask the assistant.** When the AI assistant is installed and NekoServer cannot work out how to install an app, the assistant reads the project's page and drafts the form.

Each way fills a short form (name, port, data folder) and shows a preview in plain words before anything is installed. The person always presses Add; the assistant never installs by itself.

**What your own app gets:** a card on the dashboard, an address like the built-in apps, a place in the backups, and updates with a snapshot first and an undo if the update fails.

**What it does not get:** it is not connected to the other apps automatically. That wiring (accounts, keys, libraries) is written by hand for each built-in app. The page says so plainly: your own app is looked after, not connected.

**When it cannot be done,** the page says so, says why, and says what would help. It never fails silently and never installs half an app.

**Guard rails.** A port already in use is caught in the form. An app that asks for full control of the server gets a double warning. An added app runs on its own network and cannot take a built-in app's name, port or folder.

## 3.1: recovery tools

The first half of the rescue work: the tools, with a person following along.

- **A recovery stick you boot from**, which leads you step by step through putting the system back: it finds the drives, shows what is on them, and brings NekoServer back with the settings the server saves every night. You press the buttons; it does not yet reinstall Linux by itself.
- **A memory test on the stick**, so bad memory is caught before it silently damages photos.
- **Native packages** (.deb, .rpm and an Arch package), so NekoServer installs like any other program.

## 3.2: the rescue USB drive

3.2 makes the system disk something that can always be rebuilt. If an update destroys the operating system, or the system disk dies, you boot the server from a USB stick and the server comes back.

**How it works**

1. Boot the server from the stick. For a dead disk, put a new one in first.
2. It reinstalls the same Linux on the system disk, asking no questions.
3. It installs NekoServer and recovers it with the settings the server saves every night.
4. The apps and data on the other drives are picked up as they are.

**It refreshes itself every month.** While the stick is plugged in, the server updates what is on it: the Linux installer, the current NekoServer release and the latest saved settings.

**It must never erase the wrong disk.** It identifies the system disk from the saved record, shows which disk it will erase, and refuses when it is not certain.

It starts with one Linux distribution and grows to the others once the process is dependable.

## After 3.2

Ideas noted, not planned:

- Servers with ARM processors, such as a Raspberry Pi.
- Translations of the dashboard and setup.
- A read-only connection for AI tools to ask the server how it is doing.
- More alert channels, such as Telegram and email.
- Testing on openSUSE, which is experimental today.
- A Linux base that cannot be changed while it runs, under NekoServer.

## What is tested, and how well

NekoServer already says how much testing stands behind each Linux and each way of setting up drives: its [support page](https://github.com/fp581/NekoServer-All/blob/main/nekoserver/SUPPORT.md) marks every choice as tested, experimental or not supported. The plan is to make those levels finer and to cover hardware and apps too:

| Level | What it means |
| --- | --- |
| Certified | Run on real machines before every release |
| Supported | Installed and upgraded automatically in the project's checks for every release |
| Experimental | Expected to work, little testing |
| Community | Kept working by its users, as well as they can |

## What could change this plan

- **A release takes as long as it takes.** Nothing ships on a date; it ships when its tests pass on real machines.
- **Sizes are estimates.** Nothing after 2.0 has a finished design yet, and a release that grows too big is split again.
- **Real use decides.** Once 2.0 is out, what people actually run into may move items up or down this list.

Have an idea or a problem? Open an [issue](https://github.com/fp581/NekoServer-All/issues). For a security problem, please use **Report a vulnerability** on the repository's Security tab instead.
