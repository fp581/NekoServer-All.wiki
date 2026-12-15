Customize how the NekoServer dashboard looks. This guide covers **v1.2.8**.

## The themes

| Theme | Appearance |
| --- | --- |
| **Professional** | Default. A restrained layout with a single font and color reserved for status. |
| **Moonlit Neko** | Purple and peach, a small black cat, and friendlier status messages. |
| **High contrast** | The Professional layout in black and white with stronger outlines. |
| **Ocean** | The Professional layout in deep blue-green tones. |
| **Rose** | The Professional layout in warm grays with a rose accent. |

![Moonlit Neko and Professional dashboards in dark and light mode](https://raw.githubusercontent.com/fp581/NekoServer-All/main/docs/media/looks-side-by-side.gif)

Every theme has a dark and light mode. A new browser starts in **Professional · Dark**. Moonlit Neko calls its dark and light modes **Neko night** and **Lamplight**.

Professional-style layouts pair status colors with shapes. A **circle** means healthy, a **triangle** means attention needed, a **square** means a failure, and a **ring** means the status is unknown.

## Change the theme

1. Open **Themes** from the dashboard menu.
2. Select a theme preview. The dashboard updates immediately.

You can also choose a theme under **Settings** → **Theme**.

## Switch between dark and light

Use the moon or sun button at the top right for a quick switch. For a persistent preference, open **Settings** → **Appearance** and choose **Dark**, **Light**, or **Same as this device**. Settings also controls text size and, in Moonlit Neko, cat animation.

## Where your choice is kept

| How you open the dashboard | Where it saves your appearance |
| --- | --- |
| Through Tailscale | On the server. Preferences follow you across devices using your Tailscale identity. |
| On the server itself | On the server. |
| Over your home network | In the current browser. |

The **Themes** page identifies which rule applies. Saved appearance preferences cover the theme, light or dark mode, text size, and cat animation.

## The setup window

The setup window starts in Professional, dark. Its moon or sun button changes light and dark mode, and its half-circle button switches between Professional and Moonlit Neko colors. The browser saves setup-window preferences separately.

## Read more

[Dashboard guide · Themes](https://github.com/fp581/NekoServer-All/blob/v1.2.10/nekoserver/DASHBOARD.md#themes)
