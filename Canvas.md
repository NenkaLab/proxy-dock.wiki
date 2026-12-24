<sub>**English** · [한국어](캔버스) · [日本語](キャンバス) · [简体中文](画布) · [繁體中文](畫布)</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NenkaLab/route-dock/main/docs/images/canvas-dark.png">
  <img src="https://raw.githubusercontent.com/NenkaLab/route-dock/main/docs/images/canvas-light.png" width="100%" alt="Canvas">
</picture>

Traffic flows from left to right: an **inbound** block on the left, maybe some blocks in the middle that choose a way, and an **outbound** block on the right.

## Blocks

| Kind | What it does | Examples |
|---|---|---|
| Inbound | Where traffic enters | SOCKS5, HTTP, TUN, a server for your phone |
| Middle | Chooses the way | Router, IF switch |
| Outbound | Where traffic leaves | Direct, a VPN server, a group, Block |

Add a block with the **+** button of the toolbar, or by right-clicking an empty spot. Double-click a block to edit it, and right-click an inbound block → **Run** to start its card. See [Blocks](Blocks) and [Routing](Routing) for each kind.

## Lines

- **Link**: drag from an output pin to an input pin.
- **Move a line**: grab the line itself and drag it to another pin.
- **Cut a line**: drag it onto an empty spot.

While traffic flows, lines get thicker and dots move along them. A line into **Block** blinks for each blocked connection.

## Tidying up

- **Bend points**: double-click a line to add a point, then drag it to lead the line around blocks. It snaps level with the point or pin next to it; hold Alt to place it freely. Select a point and press Delete to remove it; the line stays.
- **Line shape**: right-click the empty canvas → **Line shape** for curves, right angles or straight lines. Right-click a line to change only that one.
- **Group boxes**: select several blocks → **Group blocks**. Give the group a name and colour, or collapse it into one small block.
- **Pass-through**: a box that bundles lines so they do not cross all over the board.
- **Wireless pair**: two blocks with the same number (#1) act as one line, for blocks far apart.
- **Notes**: right-click the empty canvas → **Note**.
- **Colours**: right-click a block → **Block colour**.

None of these change how traffic flows; they only make the board easier to read.

## Inspection mode

Looks at the board without changing it. Open it from the toolbar, from the empty canvas's menu, or by right-clicking a block. A dock takes the toolbar's place until you press its X or Esc.

- **Check a connection**: press the block to start from (A), then the one it should reach (B). It says whether A leads to B and through which blocks, or why nothing passes now.
- **Test rules**: choose a card, a router or an IF and type a site or address. It names the rule that takes it, and lights the way.

## Handy tools

Right-click the empty canvas for:

- **New proxy, step by step...**: makes a proxy, starts it and checks the connection. See [Quick start](Quick-Start).
- **Snippets**: put copies of saved blocks on the board. To save some, select them, right-click → **Save as snippet**.
- **Profiles**: keep whole boards, like *Home* and *Work*, and switch between them.
- **Import a Clash / sing-box config**: turns an existing config into blocks.
- **Find a block** (Ctrl+F).

The toolbar at the bottom also has the **Minimap**: the whole board in a corner. Click it to go there.

## Keys

| Key | Does |
|---|---|
| Ctrl+Z / Ctrl+Y | Undo / redo |
| F2 · Ctrl+D · Delete | Rename · duplicate · delete |
| Enter · Shift+F10 · Ctrl+G | Edit · open the menu · group |
| Ctrl+0 | Show the whole board |
| Ctrl+F | Find a block |
| Wheel | Zoom |
| Drag with the middle button | Move the view |
| Arrow keys | Move the selected blocks |
| Ctrl + arrow keys | Go to the block before / after along the lines, or above / below |

---

← [Quick start](Quick-Start) · [Blocks](Blocks) →
