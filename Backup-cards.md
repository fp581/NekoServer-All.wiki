# Backup cards

Backup cards are SD cards and USB sticks that hold an extra copy of your photos, videos and documents. You keep them somewhere other than your home: at work, with family, or in a drawer away from the server. If a fire, a flood or a burglary takes the server and its drives, the cards are still there. This page is for release 0.52.3.

## What is copied

- The original photos and videos in Immich.
- Each person's files in Nextcloud.

Nothing else. Not Immich's albums, faces or accounts. Not films, shows or music. Not app settings. The other backups (on the HDD and the USB drive) still cover those.

**The cards are not encrypted.** Anyone who holds a card can read it. Keep the cards somewhere safe.

## Switch them on

Backup cards are off until you switch them on. Run setup (`sudo bash install.sh`). On its first page, under **Storage**, switch on **Backup cards**. See [Install and setup](Install-and-setup).

## Add a card

1. Take an **empty** SD card or USB stick, formatted as **ext4** or **exFAT**. exFAT can also be read on Windows and macOS. NekoServer never formats or erases a card: if it is not empty, format it on a computer first.
2. Plug it into the server. On a desktop it opens by itself.
3. On the dashboard, open **Backup cards**. It asks for your PIN. Press **Look for cards**.
4. An empty card says *it can be card N of the set*. Press **Use this as card N of the set**, tick that you understand the copies are not encrypted, and confirm.
5. Write the number on the card.

The cards are numbered: card 1, card 2, and so on. Together they are the **set**. If a card cannot be used, the page says why. For example: it already holds files, it belongs to another set, it is full, or it is read-only.

## How the cards are filled

Every night, an hour after the other nightly backups (06:15 with the usual times), NekoServer adds what is new or changed to the card that is plugged in. A file already on a card is not copied again. Each file is copied whole and checked before it counts. Nothing on a card is ever overwritten or deleted.

Each card holds a part of the set. Cards are not swapped in turns: a card is filled until it is full, and then the next card takes over. Keep the full cards. They keep their files for good.

Want to copy now? Press **Write to the card now** on the Backups page or the Backup cards page. Leave the card in until the Backups page says it is done.

## What the dashboard shows

- The **Backup cards** page: your cards, which one is plugged in, which one is full, how many files are on the cards, how many wait for a card, and when a card was last written.
- The **Backups** page: the card job, like the other backups.
- **Needs attention**, and your phone if you set up alerts, when a card is full or when no card was written for a long time.

## When something goes wrong

- **No card plugged in.** Nothing is written that night. The dashboard shows how many files wait. Plug a card of the set in, and they are copied the next night.
- **A card is full.** The dashboard says *Card N is full: put in a new card (it becomes card N+1)*. Add a new empty card as above. The files that waited go onto it.
- **No card written for 30 days.** You get a quiet reminder on the dashboard and on your phone. Plug a card of the set in overnight.
- **A card was taken out while it was written.** Nothing on it is lost. Plug it in again: the next run goes on where it stopped.
- **A card is locked or read-only.** SD cards have a small lock switch on the side. Slide it to unlocked and plug the card in again. A card that is read-only without the switch may be failing.
- **A card is lost.** Your photos and documents are still on the server and in its other backups. Remember that anyone who finds the card can read it.

## Get files back

- **With the server:** run `sudo bash install.sh --recover`, choose **Restore something from a backup**, then **From backup cards**. Plug in a card. The menu shows what is on it, asks for a word to look for (or every file) and a new folder, and restores into it. Nothing on the card or in your apps is changed.
- **Without the server**, on any Linux computer: every card carries its own restore tool, `NekoBackup/tools/neko-restore.py`. You need only Python 3 and the card. Mount the card read-only, go to the card's top folder, and run for example:

  ```bash
  python3 NekoBackup/tools/neko-restore.py info
  mkdir ~/restored
  python3 NekoBackup/tools/neko-restore.py restore ~/restored
  ```

  Each file is also an ordinary file under `NekoBackup/objects/`, which any program can open.

## Read more

- [BACKUP-CARDS.md](https://github.com/fp581/NekoServer-All/blob/main/nekoserver/BACKUP-CARDS.md): backup cards in full.
- [CARD-RECOVERY.md](https://github.com/fp581/NekoServer-All/blob/main/nekoserver/CARD-RECOVERY.md): getting files back from a card without NekoServer, step by step.
