# Family Nest

This page is for **2.0.0** (2.0.0-rc.1 and newer). Family Nest is not in 1.2.x.

Family Nest backs up your folders every night to the NekoServer of someone you trust, in another house: a parent, a sibling, a friend. Their server keeps your backups in a **slot** of a fixed size on its media drive, and yours can keep a slot for theirs. Everything goes over **Tailscale**, never the open internet.

- **Your files are locked before they leave.** The other server holds your backups, but can't open your files from its dashboard. It does hold a key to remove old backups, so choose someone you trust.
- **Your backups can't be deleted from your side.** A virus on your server can add backups, but not remove the old ones.
- **The Recovery Kit** (one line, locked with a passphrase you choose, saved on a USB key) brings everything back onto a new server if yours is lost.

## Setting it up

You need two NekoServers (2.0.0) with Family Nest switched on during setup, both signed in to Tailscale.

1. **On the nest** (the server that keeps the backups): open the dashboard's **Family Nest** page, make a slot (a name, a size, and their Tailscale email if you know it), and send the invite it shows **once** by a private way, not by email.
2. **Let them reach your server.** Under **Let <name> reach this server (Tailscale)**, the slot's card gives two steps with links to Tailscale's admin console:
   1. **Share this server** with their Tailscale login. They must **accept** the share in their own Tailscale account (Tailscale emails them a link).
   2. **Add the access rule** the card shows (it has a **Copy** button) to your Tailscale policy, so they reach the backup service and nothing else.

   If both servers are in the same Tailscale account, skip the share.
3. **On the other server:** paste the invite on its Family Nest page and press **Pair with this nest**, then **Test the connection**. It tells you plainly what is missing:
   - **"Step 1 is missing"**: the nest isn't in your Tailscale yet. The share wasn't sent, or wasn't accepted.
   - **"Step 2 is missing"**: the nest is there and online, but won't let you in. The access rule is missing.
   - **"Connected"**: ready. Choose the folders and the time, save the **Recovery Kit** to a USB key, and press **Back up now** for the first one.

> **Good to know:** a new Tailscale account lets every device reach every other one. With that default, the share alone is enough, and step 2 is only a tidier lock. A careful nest owner changes the default rule's `"src": ["*"]` to `"src": ["autogroup:member"]`: their own devices keep full access, and people they share with reach only what a rule allows.

## Getting files back

- **On the same server:** the Family Nest page's **Restore files** puts a backup into a new folder beside the old one.
- **On a new server, after the old one is lost:** install NekoServer with Family Nest on. Setup asks **Restore your folders from a Family Nest?** right after Tailscale and the drives. Plug in the USB key with your Recovery Kit and type its passphrase.

The full guide, with every detail: [FAMILY-NEST.md](https://github.com/fp581/NekoServer-All/blob/beta/nekoserver/FAMILY-NEST.md).
