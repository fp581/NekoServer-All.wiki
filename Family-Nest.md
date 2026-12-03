Back up folders from one NekoServer to another in a trusted household. Backups travel privately over Tailscale and are encrypted on the sending server.

> [!IMPORTANT]
> Family Nest is a **2.0.0 prerelease** feature. [v2.0.0-rc.2](https://github.com/fp581/NekoServer-All/releases/tag/v2.0.0-rc.2) includes the core backup workflow. The dedicated nest machine, multiple nests, individual-file browsing, and the family streaming library were documented in development and are marked below. Check your build before following those steps. [Stable and beta](Stable-and-beta)

- [Check requirements](#what-you-need)
- [Set up a backup](#set-it-up)
- [Save your Recovery Kit](#the-recovery-kit)
- [Get files back](#get-files-back)

## What it is

The **nest** is the NekoServer that stores the backups. It reserves a **slot** with a fixed capacity, one login, and a backup store. The sending server pairs using an **invite**, a single line beginning with `NEST1-`. That same line is the **Recovery Kit** you’ll need if you replace your server. Each completed backup creates a **restore point**.

| Protection | How it works |
| --- | --- |
| Private connection | The two servers connect over Tailscale without router port forwarding. |
| Encryption | Your server encrypts files before upload. The household hosting the slot sees status and usage, while your Recovery Kit unlocks the contents. |
| Append-only access | The sending server can add backups. The nest manages retention and has an administrator-controlled key that can remove older backups, so choose a host you trust. |
| Storage limit | Each household has a fixed-capacity slot. The host can see the last successful backup and gets a dashboard alert after three days without one. |

## What you need

- Both servers running a **2.0.0 build that includes Family Nest**, signed in to Tailscale.
- On each server, enable **Optional extras** → **Family Nest - backups with family** in setup.
- On the host’s media drive, allow space for the slot **plus 2 GB**.
- Choose folders already on your NekoServer, such as shared folders, Immich originals, or Nextcloud files. Phones and computers continue to send their files to your NekoServer through the apps you already use.

## Set it up

Open **Family Nest** in the dashboard and enter your dashboard PIN. The host creates and shares a slot. The household making the backup pairs with the slot and chooses folders.

<a name="1-the-nests-owner-signs-the-nest-machine-in-to-tailscale-once"></a>

### 1. The host checks which Tailscale machine to share

**On v2.0.0-rc.2**, use the Tailscale and access-rule instructions on the slot card when it is created. This build uses the host server’s Tailscale machine. For separate Tailscale accounts, apply the slot’s rule so the recipient can reach only the backup service.

**On a build with a dedicated nest machine**, find **The nest on Tailscale** and select **Sign the nest in to Tailscale**. Sign in to the account the host server uses and select **Connect**. The card shows **Signed in** and the name, usually `<server>-nest`. Sign this machine in before creating the slot so the slot can use it.

<a name="2-the-nests-owner-makes-a-slot"></a>

### 2. The host creates a slot

1. Under **Family backups kept here**, open **Keep a family member’s backups here**.
2. Enter **Who it is for**, **Size (GB)**, and the recipient’s Tailscale email if known. Select **Make the slot** to reserve the space.
3. Select **Show the invite**. It appears once. Send it privately over a secure channel or give it to the recipient by phone. Treat it as a password because it can unlock the backups.

<a name="3-the-nests-owner-shares-the-nest-machine"></a>

### 3. The host grants access over Tailscale

If the servers are already in the same Tailscale network, skip machine sharing. For separate networks, follow **Let [name] reach this nest (Tailscale)** on the slot card.

1. Open **Machines** in the Tailscale admin console and share the machine named by the slot card with the recipient’s Tailscale login.
2. Have the recipient accept the Tailscale share invitation using the account their server uses. That invitation is separate from the `NEST1-` backup invite.
3. Apply the access rule shown on the slot card when using the host server’s machine or when a restrictive Tailscale policy requires an explicit grant for a dedicated nest machine.

<a name="4-the-family-member-pairs"></a>

### 4. The recipient pairs and runs the first backup

1. Under **Back up this home to a family nest**, paste the `NEST1-` line into **Invite or Recovery Kit** and select **Pair with this nest**.
2. Select **Test the connection**. Use the status table below to resolve any issue.
3. Under **What is backed up, and when**, enter one folder per line. Set a daily time or select **Only when I press Back up now**. Set an upload speed limit if needed, then save.
4. Save the [Recovery Kit](#the-recovery-kit), then select **Back up now**.

| Connection result | What to check |
| --- | --- |
| **Connected** | Ready. A Tailscale relay also works, with lower throughput. |
| **Step 1 is missing** | Confirm that the host shared the correct machine and the recipient accepted with the right account. |
| **Step 2 is missing** | Check that Family Nest is enabled on the host and that the slot’s Tailscale access rule is in place. |
| **The nest is offline** | Bring the host online. Scheduled backups retry automatically. |
| **The nest refused this home’s login** | Check the invite for mistakes and confirm the slot still exists. |

## The Recovery Kit

Keep the kit away from your server. You’ll need it to open the backups after a server loss.

- **Encrypted USB key:** Under **Recovery Kit**, insert a USB key and select **Look for USB keys**. Choose the key and enter a separate passphrase of at least 12 characters twice. NekoServer writes the encrypted kit and reads it back to verify it. Keep the passphrase accessible separately.
- **Password manager or paper:** Select **Show the Recovery Kit** and save the line securely. Anyone with this line can read the backups.

## What a backup does

- NekoServer checks every 10 minutes for work. The dashboard shows **Looking at files**, **Uploading**, and **Backed up**. **Backed up, some files skipped** lists files it could not read.
- A failed backup retries up to nine times over about four hours. An interrupted upload sends the data the nest still needs.
- Both servers show **Nearly full** at 95% capacity. A full slot retains its earlier restore points.
- The host applies retention daily. Defaults are seven daily, four weekly, and six monthly restore points per slot. Use **Dry run: what would be removed?** to preview the next cleanup.
- Under **Change size or remove**, the host can increase capacity or remove the slot and its backups.

## More than one nest

**Requires a build with multiple-nest support.** Under **Back up to one more nest**, paste another invite and select **Pair with this nest too**. You can pair with up to four nests. Each runs independently and has its own folders, schedule, restore points, and Recovery Kit. Save each kit. Use **Stop backing up to [name]** to stop sending new backups to an additional nest.

## Get files back

### On the same server

1. Open **Restore files** → **Show the restore points**.
2. Pick a restore point and select the **Folders to restore**.
3. Choose **Into this new folder**. Existing files stay in place.

**On a build with individual-file browsing**, open **Bring back one file**, select **Look inside**, browse the restore point, and select **Bring back** beside the file.

### On a new server, after the old one is lost

Have your Recovery Kit and access to the machine used by the slot. For an encrypted USB kit, you also need its passphrase.

1. Enable **Family Nest** at the start of installation.
2. After Tailscale and the drives, choose **Restore from a Family Nest** when setup offers it.
3. Insert the USB key and enter its passphrase, or paste the `NEST1-` line. If you just inserted the key, select **Look again**.
4. Pick a restore point. Empty or missing folders are restored in place. For a folder that already contains files, the copy goes to a nearby folder named `Restored from Family Nest <date>`.
5. Backups continue to the same slot for the restored configuration.

If you missed the setup prompt, pair from **Invite or Recovery Kit** in the dashboard and use **Restore files**.

## The family library

**Requires a build with family library support.** This feature streams selected media from Jellyfin or Navidrome over a separate Tailscale machine, usually `<server>-library`. It can also provide Seerr for requests. Share only media you have the right to share.

### Add a family member

1. In **Family Nest** → **Share your library**, select **Sign the library in to Tailscale** and connect it once.
2. Enter the person’s name and Tailscale login. Choose libraries, title visibility, device and quality limits, and weekly request limits.
3. Select **Add the family member**. Save and share the login privately when it appears. The password is shown once.
4. Share the library machine through Tailscale. The recipient accepts with their own account and uses the applicable app address.

| App | Address |
| --- | --- |
| Jellyfin | `http://<server>-library:8096` |
| Navidrome via a Subsonic client | `http://<server>-library:4533` |
| Seerr with the Jellyfin login | `http://<server>-library:5055` |

### Choose what each person sees

Choose selected titles only (the default), all titles in selected libraries except those you hide, or all titles in selected libraries including future additions. Open **Choose their films and shows** or **Hide films or shows from them** to filter and select titles individually or in bulk. A series counts as one title. Navidrome music is shared a whole library at a time.

### What family members can do

Members can stream, keep their own history and favorites, add to the **Family picks** Jellyfin playlist, and request titles within the limits you set. Seerr requests require your approval before download. Family accounts are for streaming and requests, with access limited to the libraries you choose. The accounts stay off local TV sign-in screens.

Streaming uses your home’s upload bandwidth. Jellyfin may transcode streams to the configured quality limit. To revoke access, select **Remove** on the member’s card and stop sharing the library machine with them in Tailscale.

## Read more

[Family Nest technical guide](https://github.com/fp581/NekoServer-All/blob/beta/nekoserver/FAMILY-NEST.md)
