<sub>**English** · [한국어](캔버스) · [日本語](キャンバス) · [简体中文](画布) · [繁體中文](畫布)</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NenkaLab/proxy-dock/main/docs/images/canvas-dark.png">
  <img src="https://raw.githubusercontent.com/NenkaLab/proxy-dock/main/docs/images/canvas-light.png" width="100%" alt="Canvas">
</picture>

Traffic flows from left to right: an **inbound** block on the left, maybe some blocks in the middle that choose a way, and an **outbound** block on the right.

## Blocks

| Colour | Kind | Examples |
|---|---|---|
| Green | Inbound: where traffic enters | SOCKS5, HTTP, TUN, a server for your phone |
| Purple | Middle: chooses the way | Router, IF switch |
| Blue | Outbound: where traffic leaves | Direct, a VPN server, a group, Block |

See [Blocks](Blocks) and [Routing](Routing) for each kind.

## Lines

- **Link**: drag from an output pin to an input pin.
- **Move a line**: grab the line itself and drag it to another pin.
- **Cut a line**: drag it onto an empty spot.

While traffic flows, lines get thicker and dots move along them. A line into **Block** blinks for each blocked connection.

## Tidying up

- **Group boxes**: select several blocks → **Group blocks**. Give the group a name and colour, or collapse it into one small block.
- **Pass-through**: a box that bundles lines so they do not cross all over the board.
- **Wireless pair**: two blocks with the same number (#1) act as one line, for blocks far apart.
- **Notes**: right-click the empty canvas → **Add a note**.
- **Colours**: right-click a block → **Block colour**.

None of these change how traffic flows; they only make the board easier to read.

## Handy tools

Right-click the empty canvas for:

- **Test rules**: type a site and see which way it would go.
- **Snippets**: save some blocks and paste copies later.
- **Profiles**: keep whole boards, like *Home* and *Work*, and switch between them.
- **Import a Clash / sing-box config**: turns an existing config into blocks.
- **Search** (Ctrl+F) and **Minimap**.

## Keys

| Key | Does |
|---|---|
| Ctrl+Z / Ctrl+Y | Undo / redo |
| F2 · Ctrl+D · Delete | Rename · duplicate · delete |
| Ctrl+0 | Show the whole board |
| Ctrl+F | Find a block |
| Wheel · Shift+wheel | Zoom · scroll sideways |
| Arrow keys | Move to the next block along the lines |

---

← [Quick start](Quick-Start) · [Blocks](Blocks) →
