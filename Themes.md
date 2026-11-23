# Themes

The dashboard has two looks. Each one has a dark mode and a light mode. This page is for release 0.52.3.

![The two looks side by side](https://raw.githubusercontent.com/fp581/NekoServer-All/main/docs/media/looks-compare.webp)

## The two looks

These are the names Settings shows:

- **Moonlit Neko (with the cat)**: the look the dashboard has always had. Purple and peach colours, a small black cat on every page, and friendly words. Its dark mode is called **Neko night**, and its light mode **Lamplight** (soft and warm).
- **Professional (quiet, no cat)**: a calm panel. Only the status has colour, there is no cat, and the words are plain ("Everything is running."). It uses one font that is easy to read. Each status also has a shape (a circle when all is fine, a triangle when something needs you, a square when something is broken), so you can tell them apart without colour. Its modes are called **Dark** and **Light**.

A new browser starts with Moonlit Neko, in dark mode.

![A busy server in both looks](https://raw.githubusercontent.com/fp581/NekoServer-All/main/docs/media/looks-busy.webp)

## How to switch

- **Look:** open Settings (the ⚙ button at the top right) and choose under **Theme**.
- **Dark or light:** press the ☾ / ☀ button at the top right. Or, in Settings, choose under **Appearance**: dark, light, or **Same as this device**, which follows your phone or computer.

![Switching the look in Settings, Theme](https://raw.githubusercontent.com/fp581/NekoServer-All/main/docs/media/looks-switch.webp)

## Where your choice is kept

Your choice is saved in this browser only. Nothing on the server changes. So your phone and your laptop can each have their own look. A new browser, or a private window, starts again with the default. (For the curious: the browser keeps it in `localStorage`, under the keys `neko-look` and `neko-theme`.)

## The setup window

The setup window has its own switch, the ☾ / ☀ button at the top right. It switches between **Neko night** (the default) and **Lamplight**. It always uses the Moonlit Neko colours. It keeps its own choice: the setup window and the dashboard are different pages to the browser, so switching one does not switch the other.

More detail: [DASHBOARD](https://github.com/fp581/NekoServer-All/blob/main/nekoserver/DASHBOARD.md#themes).
