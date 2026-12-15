Keep an extra copy of your photos, videos, and documents on SD cards or USB sticks stored away from home. This guide covers **v1.2.8**.

## What is copied

| On backup cards | Covered by other server backups |
| --- | --- |
| Immich’s original photos and videos | Immich albums, face data, and accounts |
| Each person’s Nextcloud files | App settings |

Films, shows, and music are outside the scope of backup cards. Keep your other backups running.

> [!WARNING]
> Backup cards are unencrypted. Anyone with a card can read its files. Store the cards in a secure place away from your server.

## Switch them on

Run `sudo bash install.sh` from the installer folder. On the first setup page, enable **Storage** → **Backup cards**. [Install and setup](Install-and-setup)

## Add a card

1. Prepare an **empty** SD card or USB stick formatted as **ext4** or **exFAT**. exFAT also works on Windows and macOS. NekoServer expects you to prepare the card on a computer first. Formatting erases existing files.
2. Plug the card into the server. On a desktop it normally mounts automatically. On a headless server, use `lsblk -f` to identify the card’s partition before mounting it. For example, if the confirmed partition is `/dev/sdb1`:

   ```bash
   sudo mkdir -p /mnt/card
   sudo mount /dev/sdb1 /mnt/card
   ```

3. In the dashboard, open **Backup cards**, enter your PIN, and select **Look for cards**.
4. Select **Use this as card N of the set**. Acknowledge that the files are unencrypted and confirm.
5. Label the card with its assigned number. Keep cards from the same set together in your records.

The dashboard explains why a card is unavailable, such as existing files, a full card, or a card that belongs to another set.

## How the cards are filled

- The card job runs nightly, one hour after the other nightly backups (**06:15** on the default schedule).
- It copies new or changed files and reads each copy back to verify it. Files already on the card are retained.
- Use one card at a time. When it fills, keep it and add the next card to the set.
- To start immediately, select **Write to the card now** on **Backups** or **Backup cards**. Wait for **Backups** to show that the job finished before removing the card.

## What the dashboard shows

| Where | What you can see |
| --- | --- |
| **Backup cards** | The active and full cards, saved and pending file counts, and the last write |
| **Backups** | Status and result of the card job |
| **Needs attention** | Full cards and a reminder after 30 days without a write. Phone alerts also appear if configured. |

## Check your cards

About once a year, plug in each card, open **Backup cards**, and select **Check this card**. The dashboard shows progress and the result. The check reads each file and compares its checksum without writing to the card. A damaged copy stops counting as verified. The next run copies the affected file again if it is available, and the remaining verified copies stay usable.

## When something goes wrong

| What you see | What to do |
| --- | --- |
| **No card plugged in** | Insert a card from the set. Pending files will be copied on the next run. |
| **Card N is full** | Add an empty card as card N+1. Keep the full card for recovery. |
| **No card written for 30 days** | Leave a card inserted overnight or start a manual write. |
| **Card removed during a write** | Reinsert the card. The next run resumes the interrupted work. |
| **Card is read-only** | Check the SD card’s physical lock. A card that remains read-only may be failing. |
| **Card is lost** | Check your server and other backups for the files. Treat files on the missing card as readable by anyone who finds it. |
| **Server rebuilt or apps drive replaced** | Insert the old cards and choose **Take these cards back** before creating a new card 1. Once the server has its own set, it can no longer adopt the old set. The old cards remain readable for recovery. |

## Get files back

### With NekoServer

1. Run `sudo bash install.sh --recover`.
2. Select **Restore something from a backup** → **From backup cards**.
3. Insert a card. Browse or search its contents, or choose all files.
4. Choose a new destination folder. Review the source, selected files, and free space, then confirm. The restore leaves your apps and card data intact.

### With any Linux computer

Mount the card read-only and open a terminal at its top-level folder. With Python 3 installed, run:

```bash
python3 NekoBackup/tools/neko-restore.py info
mkdir ~/restored
python3 NekoBackup/tools/neko-restore.py restore ~/restored
```

You can also open the stored files directly under `NekoBackup/objects/`.

## Read more

- [Backup cards manual](https://github.com/fp581/NekoServer-All/blob/v1.2.10/nekoserver/BACKUP-CARDS.md)
- [Card recovery guide](https://github.com/fp581/NekoServer-All/blob/v1.2.10/nekoserver/CARD-RECOVERY.md)
