# Backup cards

Backup cards are SD cards and USB sticks that hold an extra copy of your photos, videos and documents, kept somewhere other than your home. If a fire, a flood or a burglary takes the server and its drives, the cards are still there. This page is for release 1.2.8.

## What is copied

| On the cards | Not on the cards |
| --- | --- |
| Immich's original photos and videos | Immich's albums, faces and accounts |
| Each person's Nextcloud files | Films, shows and music |
| | App settings |

The other backups, on the media drive and the offline backup drive, still cover the rest.

> **The cards are not encrypted.** Anyone who holds a card can read it. Keep the cards somewhere safe.

## Switch them on

Backup cards are off until you switch them on:

1. Run setup: `sudo bash install.sh`.
2. On the first page, under **Storage**, switch on **Backup cards**.

See [Install and setup](Install-and-setup).

## Add a card

1. **Prepare an empty SD card or USB stick**, formatted ext4 or exFAT. exFAT can also be read on Windows and macOS. NekoServer never formats or erases a card: if it is not empty, format it on a computer first.
2. **Plug it into the server.** On a desktop it opens as a folder by itself. Without a desktop, mount it yourself, for example `sudo mkdir -p /mnt/card && sudo mount /dev/sdb1 /mnt/card` (`lsblk -f` shows its name).
3. **On the dashboard, open Backup cards** and enter your PIN. Press **Look for cards**. Each card is listed with what it is.
4. **An empty card says it can be card N of the set.** Press **Use this as card N of the set**, tick that you understand the copies are not encrypted, and confirm.
5. **Write the number on the card.**

The cards are numbered card 1, card 2, and so on. Together they are **the set**. If a card cannot be used, the page says why: for example, it already holds files, it belongs to another set, or it is full.

## How the cards are filled

- **Every night**, an hour after the other nightly backups (06:15 with the usual times), NekoServer copies what is new or changed to the card that is plugged in.
- **Each file is copied once.** It is read back and checked before it counts. Nothing on a card is ever overwritten or deleted.
- **One card at a time.** A card is filled until it is full; then the next card takes over. Keep the full cards: they keep their files for good.
- **To copy now**, press **Write to the card now** on the Backups page or the Backup cards page. Leave the card in until the Backups page says it is done.

## What the dashboard shows

- **Backup cards:** your cards, which one is plugged in, which are full, how many files are on the cards, how many wait for a card, and when a card was last written.
- **Backups:** the card job, like the other backups.
- **Needs attention**, and your phone if you set up alerts: when a card is full, or when no card was written for 30 days.

## Check your cards

An SD card can go bad over the years. Once a year or so:

1. Plug the card in.
2. On the Backup cards page, press **Check this card** on its row.
3. Every copy on the card is read and compared with its checksum. The page shows the progress, then the result.

A damaged copy no longer counts, and the next run copies that file again onto the card that is plugged in. Keep the card: its other copies are fine. A check changes nothing on the card.

## When something goes wrong

| What you see | What to do |
| --- | --- |
| **No card plugged in** | Nothing is written that night, and the dashboard shows how many files wait. Plug in a card of the set; they are copied the next night. |
| **Card N is full** | Add a new empty card as above; it becomes card N+1. The files that waited go onto it. |
| **No card written for 30 days** | A quiet reminder appears on the dashboard and on your phone. Plug a card of the set in overnight. |
| **A card was taken out while it was written** | Nothing on it is lost. Plug it in again; the next run continues where it stopped. |
| **The card is read-only** | SD cards have a small lock switch on the side. Slide it to unlocked and plug the card in again. A card that is read-only without the switch may be failing. |
| **A card is lost** | Your photos and documents are still on the server and in its other backups. Anyone who finds the card can read it. |
| **The server was set up again, or the apps drive replaced** | The Backup cards page lists your old cards as cards of an older set. Plug them in and press **Take these cards back**: the server makes them its own set again, without copying anything twice. |

## Get files back

**With the server:**

1. Run `sudo bash install.sh --recover`.
2. Choose **Restore something from a backup**, then **From backup cards**.
3. Plug in a card. The menu shows what is on it.
4. Type a word to look for (or choose every file) and a new folder. The files are restored into that folder.

Nothing on the card or in your apps is changed.

**Without the server**, on any Linux computer: every card carries its own restore tool. You need only Python 3 and the card. Mount the card read-only, go to its top folder, and run:

```bash
python3 NekoBackup/tools/neko-restore.py info
mkdir ~/restored
python3 NekoBackup/tools/neko-restore.py restore ~/restored
```

Every file is also an ordinary file under `NekoBackup/objects/`, which any program can open. [CARD-RECOVERY.md](https://github.com/fp581/NekoServer-All/blob/main/nekoserver/CARD-RECOVERY.md) explains each step.

## Read more

- [BACKUP-CARDS.md](https://github.com/fp581/NekoServer-All/blob/main/nekoserver/BACKUP-CARDS.md): backup cards in full.
- [CARD-RECOVERY.md](https://github.com/fp581/NekoServer-All/blob/main/nekoserver/CARD-RECOVERY.md): getting files back from a card without NekoServer.
