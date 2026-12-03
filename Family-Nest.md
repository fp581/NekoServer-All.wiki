Back up folders from one NekoServer to another in a trusted household. Backups travel privately over Tailscale and are encrypted on the sending server.

> [!IMPORTANT]
> This guide covers **v2.0.0-rc.2**. It includes encrypted backups to one nest, folder restores, and recovery on a replacement server. [v2.0.0-rc.2 release notes](https://github.com/fp581/NekoServer-All/releases/tag/v2.0.0-rc.2) · [Tagged Family Nest guide](https://github.com/fp581/NekoServer-All/blob/v2.0.0-rc.2/nekoserver/FAMILY-NEST.md)

- [Check requirements](#what-you-need)
- [Set up a backup](#set-it-up)
- [Save your Recovery Kit](#the-recovery-kit)
- [Get files back](#get-files-back)
- [Planned features](#planned-features)

## What it is

The **nest** is the NekoServer that stores the backups. It reserves a **slot** with a fixed capacity, one login, and a backup store. The sending server pairs using an **invite**, a single line beginning with `NEST1-`. That same line is the **Recovery Kit** you’ll need if you replace your server. Each completed backup creates a **restore point**.

| Protection | How it works |
| --- | --- |
| Private connection | The two servers connect over Tailscale without router port forwarding. |
| Encryption | Your server encrypts files before upload. The household hosting the slot sees status and usage, while your Recovery Kit unlocks the contents. |
| Append-only access | The sending server can add backups. The nest manages retention and has an administrator-controlled key that can remove older backups, so choose a host you trust. |
| Storage limit | Each household has a fixed-capacity slot. The host can see the last successful backup and gets a dashboard alert after three days without one. |

## What you need

- Both servers running **v2.0.0-rc.2**, signed in to Tailscale. [Stable and beta](Stable-and-beta)
- On each server, enable **Optional extras** → **Family Nest - backups with family** in setup.
- On the host’s media drive, allow space for the slot **plus 2 GB**.
- Choose folders already on your NekoServer, such as shared folders, Immich originals, or Nextcloud files. Phones and computers continue to send their files to your NekoServer through the apps you already use.

## Set it up

Open **Family Nest** in the dashboard and enter your dashboard PIN. The host creates and shares a slot. The household making the backup pairs with the slot and chooses folders.

<a name="1-the-nests-owner-signs-the-nest-machine-in-to-tailscale-once"></a>

### 1. The host identifies the server in Tailscale

Use the host server’s existing Tailscale machine. The slot card shows which machine to share when sharing is needed, along with the access rule.

<a name="2-the-nests-owner-makes-a-slot"></a>

### 2. The host creates a slot

1. Under **Family backups kept here**, open **Keep a family member’s backups here**.
2. Enter **Who it is for**, **Size (GB)**, and the recipient’s Tailscale email if known. Select **Make the slot** to reserve the space.
3. Select **Show the invite**. It appears once. Send it privately over a secure channel or give it to the recipient by phone. Treat it as a password because it can unlock the backups.

<a name="3-the-nests-owner-shares-the-nest-machine"></a>

### 3. The host grants access over Tailscale

1. **For separate Tailscale accounts:** Under **Let [name] reach this server (Tailscale)**, open **Machines** and share the host machine with the recipient. They accept the share using the account their server uses. This invitation is separate from the `NEST1-` backup invite.
2. **For both shared and separate accounts:** Open **Access controls** and apply the backup-service rule shown on the slot card. If the card uses a placeholder email, replace it with the recipient’s Tailscale email. The rule grants access to the backup service. Existing broader rules may still grant access to other services.

<a name="4-the-family-member-pairs"></a>

### 4. The recipient pairs and runs the first backup

1. Under **Back up this home to a family nest**, paste the `NEST1-` line into **Invite or Recovery Kit** and select **Pair with this nest**.
2. Select **Test the connection**. Use the status table below to resolve any issue.
3. Under **What is backed up, and when**, enter one folder per line. Set a daily time or select **Only when I press Back up now**. Set an upload speed limit if needed, then save.
4. Save the [Recovery Kit](#the-recovery-kit), then select **Back up now**.

| Connection result | What to check |
| --- | --- |
| **Connected** | Ready. A Tailscale relay also works, with lower throughput. |
| **Step 1 is missing** | Confirm that the recipient’s server can see the host in Tailscale. If the accounts are separate, check that the recipient accepted the share with the right account. |
| **Step 2 is missing** | Check that Family Nest is enabled on the host and that the slot’s Tailscale access rule is in place. |
| **The nest is offline** | Bring the host online. Scheduled backups retry automatically. |
| **The nest refused this home’s login** | Check the invite for mistakes and confirm the slot still exists. |

## The Recovery Kit

Keep the kit away from your server. You’ll need it to open the backups after a server loss.

- **Encrypted USB key:** Under **Recovery Kit**, insert a USB key and select **Look for USB keys**. Choose the key and enter a separate passphrase of at least 12 characters twice. NekoServer writes the encrypted kit and reads it back to verify it. Keep the passphrase accessible separately.
- **Password manager or paper:** Select **Show the Recovery Kit** and save the line securely. Anyone with this line can read the backups.

## What a backup does

- NekoServer checks every 10 minutes for work. The dashboard shows **Looking at files**, **Uploading**, and **Backed up**. **Backed up, some files skipped** lists files it could not read.
- A retryable failure gets up to **nine attempts total**, counting the first attempt, over about four hours. A full slot or refused login requires action before another attempt. An interrupted upload can resend data from after restic’s last index checkpoint.
- Both servers show **Nearly full** at 95% capacity. A full slot retains its earlier restore points.
- The host applies retention daily. Defaults are seven daily, four weekly, and six monthly restore points per slot. Use **Dry run: what would be removed?** to preview the next cleanup.
- Under **Change size or remove**, the host can increase capacity or permanently delete the slot and its backups.

## Get files back

### On the same server

1. Open **Restore files** → **Show the restore points**.
2. Pick a restore point and select the **Folders to restore**.
3. Choose **Into this new folder** and use a new or empty destination. Existing files stay in place.

### On a new server, after the old one is lost

Have your Recovery Kit and access to the machine used by the slot. For an encrypted USB kit, you also need its passphrase.

1. Enable **Family Nest** at the start of installation.
2. After Tailscale and the drives, choose **Restore from a Family Nest** when setup offers it.
3. Insert the USB key and enter its passphrase, or paste the `NEST1-` line. If you just inserted the key, select **Look again**.
4. Pick a restore point. Empty or missing folders are restored in place. For a folder that already contains files, the copy goes to a nearby folder named `Restored from Family Nest <date>`. Setup waits before starting the apps.
5. Backups continue to the same slot for the restored configuration.

If you missed the setup prompt, pair from **Invite or Recovery Kit** in the dashboard and use **Restore files**.

<a name="more-than-one-nest"></a>
<a name="the-family-library"></a>
<a name="add-a-family-member"></a>
<a name="choose-what-each-person-sees"></a>
<a name="what-family-members-can-do"></a>

## Planned features

The rc.2 release notes list the family streaming library, a sharing wizard, and support for more than one nest as upcoming. In the tagged rc.2 workflow, share the host’s existing Tailscale machine and restore whole folders. [rc.2 release notes](https://github.com/fp581/NekoServer-All/releases/tag/v2.0.0-rc.2) · [Tagged Family Nest guide](https://github.com/fp581/NekoServer-All/blob/v2.0.0-rc.2/nekoserver/FAMILY-NEST.md)

## Read more

[Family Nest technical guide for v2.0.0-rc.2](https://github.com/fp581/NekoServer-All/blob/v2.0.0-rc.2/nekoserver/FAMILY-NEST.md)
