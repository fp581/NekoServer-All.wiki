# Family Nest

Back up your folders to the NekoServer of someone you trust, in another house, and keep room on your server for their backups in return.

> **Coming in 2.0.0.** Family Nest is not in the 1.2 releases. It is in the 2.0.0 release candidates, which you can try with [Join the beta](Stable-and-beta). The newest release candidate, 2.0.0-rc.2, has the backups themselves. The nest machine, more than one nest, bringing back one file and the family library are finished in development and not yet in a release candidate.

## What it is

A fire, a flood or a burglary that takes your server leaves a copy of your files across town. Family Nest makes that copy every night, to a family member's NekoServer: a parent, a sibling, a friend.

- **No router settings.** Both servers talk over Tailscale, which works behind any home router. No port is opened.
- **Encrypted before it leaves.** Your files are encrypted on your server before they are sent. The person who keeps your backups cannot open them from their dashboard or their folders.
- **Your backups cannot be deleted from your side.** Your server can only add backups. Old ones are removed by the server that keeps them, so a virus on your computers cannot delete them.
- **A fixed amount of room.** Each family gets a slot of a fixed size, so one family cannot fill the other's drive.
- **Both sides can see how it is going.** The keeper sees your slot's size, how much is used and when your last backup arrived. If your backups stop for 3 days, their dashboard tells them.

The keeper's server holds one key that can remove your old backups. Using it takes their administrator password and work by hand in a terminal. Choose someone you trust.

## Words used here

| Word | Meaning |
| --- | --- |
| **Nest** | The server that keeps a family member's backups. |
| **Slot** | The room one family has on a nest: a size in GB, a login and one backup store. |
| **Invite** | One line starting with `NEST1-` that the nest makes for a slot. The other server pastes it to pair. |
| **Recovery Kit** | The same line, kept safe away from your server, so a new server can get your files back. |
| **Restore point** | One backup, as it was at one moment. |

## What you need

- **NekoServer 2.0.0 on both servers**, each signed in to Tailscale.
- **Family Nest switched on** on both: on setup's first page, under **Optional extras**, switch on **Family Nest - backups with family**.
- **On the nest:** free room on the media drive for the slot, plus 2 GB.

Your family's own computers and phones are not set up directly. Your NekoServer backs up the folders on it: the shared folders, Immich's photos, Nextcloud's files, or any folder you name.

## Set it up

Two servers take part: **the nest**, which keeps the backups, and **the family member's server**, which backs up to it. Steps 1 to 3 are done by the nest's owner, step 4 by the family member. The dashboard uses the names you give, shown below as *name*. Everything is on the dashboard's **Family Nest** page, which asks for the dashboard PIN.

### 1. The nest's owner signs the nest machine in to Tailscale (once)

The nest machine is a Tailscale machine of its own, named like `<server>-nest`, that runs only the backup service. Sharing it gives a family member the backup service and nothing else of the server.

1. On the nest's **Family Nest** page, find the card **The nest on Tailscale**.
2. Press **Sign the nest in to Tailscale**, open the link, sign in with the Tailscale account this server uses, and press **Connect**.
3. The card shows **Signed in**, with the machine's name.

### 2. The nest's owner makes a slot

1. Under **Family backups kept here**, find **Keep a family member's backups here**.
2. Fill in **Who it is for** (the family member's household name), **Size (GB)**, and, if you know it, **Their Tailscale login (email)**. Press **Make the slot**. The room is set aside on the media drive at once.
3. Press **Show the invite**. It is shown **once**. Press **Copy** and send it to the family member privately, by a message app or a phone call. Not by email: anyone with the invite can read their backups.

### 3. The nest's owner shares the nest machine

The slot's card shows the steps under **Let *name* reach this nest (Tailscale)**:

1. Press **Open Machines** to open Tailscale's admin console.
2. Find `<server>-nest`, open its **⋯** menu, choose **Share…**, and send the share to the family member's Tailscale login.
3. The family member opens the link Tailscale emails them and accepts the share, signed in to the Tailscale account their server uses.

**Only if your Tailscale policy is strict.** A new Tailscale account lets people you share with reach the machines you share, so the share is enough. If you have changed your policy so that shared-in people reach only what a rule allows, open **Only if your Tailscale policy is strict** on the slot's card, copy the rule it shows, and add it under **Access controls** in Tailscale.

A slot made before the nest machine was signed in uses the nest's whole server instead. Its card then shows two steps: share the server with the family member, and add the access rule it shows, which lets them reach the backup service only. If both servers are in one Tailscale account, skip the share.

### 4. The family member pairs

1. On the family member's **Family Nest** page, under **Back up this home to a family nest**, paste the invite into **Invite or Recovery Kit** and press **Pair with this nest**.
2. Press **Test the connection**. It says one of these:

   | The page says | What it means |
   | --- | --- |
   | **Connected** (directly, or through a Tailscale relay) | Ready. A relay works, only slower. |
   | **Step 1 is missing** | The nest's machine is not in your Tailscale: the share was not sent, or not accepted. |
   | **Step 2 is missing** | The nest's machine is online, but its backup service does not let you in: the access rule is missing, or Family Nest is off on the nest. |
   | **The nest is offline** | The nest is switched off or offline. Backups wait and try again by themselves. |
   | **The nest refused this home's login** | The invite was mistyped, or the slot was removed. |

3. Under **What is backed up, and when**, put one folder per line, choose **Every day at** a time (or **Only when I press Back up now**), and optionally an upload speed limit. Save.
4. **Save the Recovery Kit** (see below).
5. Press **Back up now** for the first backup.

## The Recovery Kit

If your server is ever lost, a new server needs the Recovery Kit to open the backups. Without it, nobody can. Keep it away from the server.

- **On a USB key** (recommended): under **Recovery Kit**, plug in a USB key, press **Look for USB keys**, choose it, and type a passphrase twice (12 characters or more; not the dashboard PIN). The kit is saved on the key, encrypted with that passphrase, and read back to check it.
- **On paper or in a password manager:** press **Show the Recovery Kit** and keep a copy. It is not encrypted: anyone with it can read the backups.

## What a backup does

- Every 10 minutes the server looks whether a backup is due.
- The page shows **Looking at files**, then **Uploading** with the progress, then **Backed up** once the nest confirms the restore point.
- **Backed up, some files skipped** means some files could not be read; the page lists them.
- **When a backup fails**, it tries again by itself, 9 times over about four hours, and the page says **Waiting to retry**. An upload that was cut off sends only what had not arrived.
- At **95%** of the slot, both servers say **Nearly full**. A full slot keeps every earlier restore point.

The nest removes old restore points once a day. By default it keeps 7 daily, 4 weekly and 6 monthly ones per slot. **Dry run: what would be removed?** lists exactly what the next tidy-up removes. Under **Change size or remove**, the nest's owner can make a slot bigger (never smaller) or remove it with its backups.

## More than one nest

A second family member can keep a copy too, in another house. If one nest is switched off or lost, the other still has your backups.

1. Pair with the first nest as above.
2. Under **Back up to one more nest**, paste the second invite and press **Pair with this nest too**.

You can back up to up to 4 nests. Each has its own card, **Also backing up to <their name>**, with its own folders, time, restore points and **Recovery Kit**. Save each kit: a kit opens the backups at its own nest only. The backups to each nest run on their own, so a slow or offline nest never holds up the others. **Stop backing up to <their name>** ends the backups to a nest added later.

## Get files back

### On the same server

**A whole folder:**

1. Open **Restore files** and press **Show the restore points**.
2. Choose a restore point, tick the **Folders to restore**, and choose **Into this new folder**.

**One file:**

1. Under **Bring back one file**, press **Look inside**. The restore point opens like a folder.
2. Click a folder to go into it (**Up** goes back).
3. Press **Bring back** next to the file.

Restored files always go into a new folder, so nothing on the server is overwritten.

### On a new server, after the old one is lost

You need the Recovery Kit (the USB key and its passphrase, or the `NEST1-` line), and the nest's machine shared with your new server's Tailscale account.

1. Install NekoServer and switch on **Family Nest** on setup's first page.
2. Right after Tailscale and the drives, setup asks **Restore your folders from a Family Nest?** Choose **Restore from a Family Nest**.
3. Setup asks **Where is your Recovery Kit?** Plug in the USB key, choose it (press **Look again** if you plugged it in just now), and type its passphrase. Or paste the `NEST1-` line instead.
4. Setup pairs with your slot, tests the connection and lists the restore points, newest first. Choose one.
5. The restore runs while setup goes on. Missing or empty folders are restored in place; a folder that already has files gets the copy beside it, in `Restored from Family Nest <date>`.
6. Backups then continue to the same slot, with the same folders.

Missed the question? On the dashboard, paste the kit under **Invite or Recovery Kit**, pair, then use **Restore files**.

## The family library

A server that keeps family backups can also share films, shows and music with family members, by streaming. Nothing is copied to them, and you can take access back with one click. It needs Jellyfin or Navidrome on your server. Share only what you have the right to share.

The library has a Tailscale machine of its own, named like `<server>-library`. It offers only Jellyfin, Navidrome and Seerr, whichever you have, and nothing else of your server.

### Add a family member

1. On the **Family Nest** page, under **Share your library**, press **Sign the library in to Tailscale** once, and sign in as for the nest machine.
2. Fill in **Add a family member**:
   - **Their name** (their login is made from it) and **Their Tailscale login (email)**.
   - **Libraries** to share.
   - **Which films and shows** they see (below).
   - **Devices signed in at once**, the **Quality**, and how many **films** and **seasons of shows they may ask for, a week**.
3. Press **Add the family member**. Their login and password are shown **once**: send them now. NekoServer does not keep the password.
4. In Tailscale's **Machines** page, share `<server>-library` with their email. They accept it in their own Tailscale account.
5. They add `http://<server>-library:8096` in the Jellyfin app and sign in. For music, they use a Subsonic app (such as Amperfy, Symfonium or Feishin) with `http://<server>-library:4533` and the same login.

### Choose what each person sees

| Which films and shows | What they see |
| --- | --- |
| **Only the films and shows I pick** (the default) | Nothing until you pick titles on their card. |
| **Everything in the ticked libraries, except the ones I untick** | The ticked libraries, without the titles you untick. |
| **Everything in the ticked libraries** | Everything, including what you add later. |

To pick titles, open **Choose their films and shows** (or **Hide films or shows from them**) on their card. Filter by name, genre, years or rating, press **Show**, then tick titles one by one or press **Share all shown** (or **Hide all shown**). A series counts as one title. Music is shared a whole Navidrome library at a time.

### What family members can do

- **Watch and listen** with their own login, history and favourites. They cannot download, delete or change anything, and they do not appear on your TVs' sign-in screens.
- **Ask for films and shows** in Seerr at `http://<server>-library:5055`, with their Jellyfin login, up to the weekly limits you set. Nothing is downloaded until you approve the request in Seerr.
- **Share recommendations** in **Family picks**, a Jellyfin playlist that everyone can add to.

The limit is your home's upload speed: a film at 8 Mbps uses 8 Mbps of it. Jellyfin lowers the quality to the cap you chose, which takes some of the server's power.

**Remove** on a family member's card removes their Jellyfin login first, so they lose access at once, then their other logins. Stop sharing the library machine with them in Tailscale too.

## Read more

- [FAMILY-NEST.md](https://github.com/fp581/NekoServer-All/blob/beta/nekoserver/FAMILY-NEST.md): Family Nest in full, including security notes and opening a Recovery Kit by hand.
