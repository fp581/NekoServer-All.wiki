# Themes

How to change the dashboard's look, and switch between dark and light mode. This page is for release 1.2.8.

![Moonlit Neko and Professional on the same pages, dark then light](https://raw.githubusercontent.com/fp581/NekoServer-All/main/docs/media/looks-side-by-side.gif)

## The themes

| Theme | What it looks like |
| --- | --- |
| **Professional (quiet, no cat)** | The default. A calm panel where only the status has colour, one easy-to-read font, and plain words ("Everything is running."). |
| **Moonlit Neko (with the cat)** | Purple and peach colours, a small black cat on every page, and friendly words. |
| **High contrast** | Professional's layout in black on white, or white on black, with strong lines. |
| **Ocean** | Professional's layout in deep blue-greens. |
| **Rose** | Professional's layout in warm greys, with a rose accent. |

Every theme has a dark and a light mode. A new browser starts with Professional, in dark mode. In Moonlit Neko the two modes are called **Neko night** and **Lamplight**.

In the Professional layouts, every status also has a shape, so you can tell them apart without colour: a **circle** when all is fine, a **triangle** when something needs you, a **square** when something is broken, and a **ring** when it is not known yet.

## Change the theme

1. Open **Themes** in the dashboard's menu. Every theme is shown as a card, with a small picture of it in dark and light.
2. Press a theme's picture. The dashboard changes at once.

**Settings** (the ⚙ button at the top right), under **Theme**, has the same list.

## Switch between dark and light

- Press the ☾ / ☀ button at the top right, or
- open **Settings** and choose under **Appearance**: dark, light, or **Same as this device** to follow your phone or computer.

Settings also has the text size and, in Moonlit Neko, the cat's animation.

## Where your choice is kept

- **Through Tailscale**, the server remembers your choice for you. It follows you to every device you open the dashboard on through Tailscale.
- **In the server's own browser**, the server remembers it too.
- **On the home network**, the dashboard cannot tell who you are, so each browser keeps its own choice.

The **Themes** page says which of these applies to the device you are using. The server keeps only your theme, light or dark, text size and the cat's animation; nothing else changes.

## The setup window

The setup window has the same two looks. It starts in Professional, dark. The ☾ / ☀ button at its top right switches between dark and light, and the ◐ button switches to Moonlit Neko's colours and back. The browser remembers your choice for the setup window separately from the dashboard.

## Read more

- [DASHBOARD.md, Themes](https://github.com/fp581/NekoServer-All/blob/main/nekoserver/DASHBOARD.md#themes)
