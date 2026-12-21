Back up folders from one NekoServer to another in a family member’s home. Backups travel privately over Tailscale, and your server encrypts them before they leave.

> [!IMPORTANT]
> This guide covers **v2.0.0-rc.13**. Family Nest is still a beta. Try it with folders you also store somewhere else before you rely on it. [v2.0.0-rc.13 release notes](https://github.com/fp581/NekoServer-All/releases/tag/v2.0.0-rc.13) · [Tagged Family Nest guide](https://github.com/fp581/NekoServer-All/blob/v2.0.0-rc.13/nekoserver/FAMILY-NEST.md)

- [Check requirements](#what-you-need)
- [Set up a backup](#set-it-up)
- [Save your Recovery Kit](#the-recovery-kit)
- [Get files back](#get-files-back)
- [More than one nest, and sharing your library](#planned-features)

## What it is

The **nest** is the NekoServer that stores the backups. For each family it makes a **space**: a fixed amount of room, one login and one place for backups. Your server connects to the space with an **invite**, one line that starts with `NEST1-`. That same line is your **Recovery Kit**, which you need if you ever replace your server. Each finished backup is listed by its date.

| Protection | How it works |
| --- | --- |
| Private connection | The two servers talk over Tailscale. You open no ports on your router. |
| Encryption | Your server encrypts your files before it sends them. The nest’s owner sees how big your space is, how full it is, and when each backup came in. Their server also holds a key that opens your backups, so choose a nest you trust. |
| Add-only access | Your server can only add backups. The nest deletes old ones on its own schedule, so a virus on your computers can’t delete them. |
| Fixed size | Each family’s space has a set size in GB. The nest’s owner can make it bigger. If your backups stop for 3 days, their dashboard and phone alerts tell them. |

## What you need

- **v2.0.0-rc.13** on both servers, signed in to Tailscale. [Stable and beta](Stable-and-beta)
- On each server, switch on **Optional extras** → **Family Nest - backups with family** in setup.
- On the nest’s media drive, room for the space **plus 2 GB**.
- Folders that are already on your NekoServer, such as the shared folders, Immich’s photos or Nextcloud’s files. Phones and computers keep sending their files to your NekoServer through the apps you already use.

## Set it up

Open **Family Nest** on the dashboard and enter your PIN. The nest’s owner makes a space and shares the nest. The family member connects to it and chooses folders.

<a name="1-the-nests-owner-signs-the-nest-machine-in-to-tailscale-once"></a>

### 1. The nest’s owner signs the nest in to Tailscale

You do this once, before the first space. On the card **The nest on Tailscale**, press **Sign the nest in to Tailscale**. Open the link, sign in with your server’s Tailscale account and press **Connect**. This gives the nest a Tailscale machine of its own that runs only the backup service. In Tailscale’s **Machines** page, open its **⋯** menu and choose **Disable key expiry**.

<a name="2-the-nests-owner-makes-a-slot"></a>

### 2. The nest’s owner makes a space

1. Under **Family backups stored here**, find the card **Store a family member’s backups here**.
2. Fill in **Who it is for** and **Size (GB)**. If you know it, also fill in **Their Tailscale login (email)**. Press **Make room for their backups**. The room is set aside on the media drive at once.
3. Press **Show the invite**. It is shown once, then deleted from your server. Send it in a private message or read it out on the phone. Don’t send it by email. Anyone with the invite can open the backups.

<a name="3-the-nests-owner-shares-the-nest-machine"></a>

### 3. The nest’s owner shares the nest over Tailscale

1. **If you use two Tailscale accounts:** open **Let *name* reach this nest (Tailscale)** on the space’s card. Press **Open Machines**, find the nest machine, open its **⋯** menu, choose **Share…** and send the share to the family member’s Tailscale login. They must accept it with the account their server uses. This share is separate from the `NEST1-` invite.
2. **Only if your Tailscale policy is strict:** press **Open Access controls** and add the rule shown on the card. If the rule shows `family-member@example.com`, put their Tailscale email in its place. A new Tailscale account needs no rule.

If both servers use one Tailscale account, skip the share.

<a name="4-the-family-member-pairs"></a>

### 4. The family member connects and runs the first backup

1. Under **Back up this home to a family nest**, paste the `NEST1-` line into the box and press **Connect to this nest**.
2. Press **Test the connection**. The table below says what each answer means.
3. Under **What is backed up, and when**, put one folder per line. Choose a time under **Every day at**, or tick **Only when I press Back up now**. If you like, set an **Upload speed limit (Mbps)**. Press **Save settings**.
4. Save the [Recovery Kit](#the-recovery-kit), then press **Back up now**.

| Connection test says | What to do |
| --- | --- |
| **Connected. Your backups can reach the nest.** | Nothing. It also says whether the connection is direct or goes through a Tailscale relay. A relay works, only slower. |
| **Step 1 is missing** | The nest is not shared with your Tailscale yet, or you have not accepted the share. Accept it with the account your server uses. |
| **Step 2 is missing** | The nest is online, but its backup service does not let your server in. Ask the nest’s owner to add the access rule, and to check that Family Nest is switched on. |
| **The nest is offline** | Ask the nest’s owner to switch their server on. Your backups wait and try again by themselves. |
| **The nest refused your server’s login** | The invite was mistyped, or the space was deleted. Ask for a new invite. |
| **The nest cannot find your space right now** | Ask the nest’s owner whether their page says **Its drive is not connected** for your space. If so, the drive needs connecting, and your backups are still there. The space must not be deleted and made again. |

## The Recovery Kit

Keep the kit away from your server. A new server needs it to open your backups after a server loss.

- **On a USB key:** on the **Recovery Kit** card, plug in a USB key and press **Look for USB keys**. Choose the key, type a passphrase of 12 characters or more twice, and press **Save the kit on this USB key**. NekoServer reads the kit back to check it. Store the passphrase somewhere else.
- **On paper or in a password manager:** press **Show the Recovery Kit** and store the line safely. Anyone with this line can open the backups. Then press **I keep it on paper** or **I keep it in a password manager**, so the reminder stops.

## What a backup does

- Every 10 minutes, your server looks whether a backup is due. The card shows **Preparing**, then **Uploading**, then **Backed up**. **Backed up, some files skipped** lists the files it could not read.
- When a backup fails, the card says **Waiting to try again**. It tries **9 times in all**, counting the first try, over about four hours. A full space or a refused login needs you to act first. An upload that was cut off sends again only what had not reached the nest yet.
- The nest says **Nearly full** at 95%. Your own server says it from 90%, because it can only measure what your backups use. A full space keeps its earlier backups.
- The nest deletes old backups once a day, at the time under **When old backups are deleted**. By default it keeps 7 daily, 4 weekly and 6 monthly backups for each space. **Show what the next clean-up deletes** lists what the next clean-up will delete.
- Under **Change size or delete**, the nest’s owner can make a space bigger, or delete the space and every backup in it.

## Get files back

### On the same server

1. On the **Restore files** card, press **Show the backups**.
2. Choose one under **Backup to restore from**. Under **What to restore**, keep **Only the folders ticked below** and tick the folders, or choose **Everything in this backup**.
3. Check the folder under **Into this new folder**, then press **Restore into the new folder**. Files always go into a new or empty folder, so nothing on your server is overwritten.

### On a new server, after the old one is lost

Have your Recovery Kit ready. For a kit on a USB key, you also need its passphrase. The nest must be shared with your new server’s Tailscale account.

1. Switch on **Family Nest** on setup’s first page.
2. After Tailscale and the drives, setup asks **Restore your folders from a Family Nest?** Choose **Restore from a Family Nest**.
3. At **Where is your Recovery Kit?**, plug in the USB key, choose it and type its passphrase. If you plugged it in just now, choose **Look again**. Or choose **I will type the kit** and paste the `NEST1-` line.
4. Choose a backup from the list. Each folder goes back to its own place. A file that is already there stays, and is never overwritten. Setup waits for the restore before it starts the apps.
5. When the restore has finished, backups go on to the same space, with the same folders.

If you skipped this in setup, connect on the dashboard with **Invite or Recovery Kit** and use **Restore files**. From there, files go into a new folder of your choice, never back into their own places.

<a name="more-than-one-nest"></a>
<a name="the-family-library"></a>
<a name="add-a-family-member"></a>
<a name="choose-what-each-person-sees"></a>
<a name="what-family-members-can-do"></a>
<a name="planned-features"></a>

## More than one nest, and sharing your library

- **More than one nest.** Once your first nest is connected, go to **Back up to one more nest**, paste the second invite and press **Connect to this nest too**. You can have up to 4 nests. Each nest has its own folders, time and Recovery Kit. **Stop backing up to *name*** ends the backups to a nest you added later.
- **Share your library.** A server that stores family backups can also stream its films, shows and music to family. Under **Share your library**, press **Sign the library in to Tailscale** once. Then, on the card **Add a family member**, choose what they may see and press **Add the family member**. Their login is shown once. **Remove *name*** takes their access away.

The technical guide explains both in full.

## Read more

[Family Nest technical guide for v2.0.0-rc.13](https://github.com/fp581/NekoServer-All/blob/v2.0.0-rc.13/nekoserver/FAMILY-NEST.md)
