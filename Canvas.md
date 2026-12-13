<sub>[한국어](Canvas-ko)</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NenkaLab/proxy-dock/main/docs/images/canvas-dark.png">
  <img src="https://raw.githubusercontent.com/NenkaLab/proxy-dock/main/docs/images/canvas-light.png" width="100%" alt="Canvas">
</picture>

## Link and edit

- Add blocks of each kind from the top menu. Drag a block's output pin to another block's input pin to link them.
- Double-click a block to edit, wheel to zoom, Shift+wheel or a horizontal gesture to pan.
- Right-click menu of a block: edit, rename, duplicate, delete, copy address/link for clients, use as the PC proxy, choose group member, IF switch, block colour and more.
- **Snippets**: select blocks, then More options → **Save as snippet**. The empty canvas's menu → Snippets puts a copy where you clicked, any number of times (new names and ports, the links among them kept). Passwords and keys are not kept: type them again. They are stored in snippets.json beside the settings.
- **Test rules** (the empty canvas's menu, or More options): choose a card and type a site or address (and a port, program, client address). It names the rule that takes it, or the default way, and lights that way on the canvas. Rules with GeoIP / GeoSite are named but not checked; a site name is not looked up for IP rules.
- **Schedules**: a card (start / stop at), an IF switch (turn on / off at) and a hand-picked group (members by time, e.g. `08:00 Work, 18:00 Home`) have a Schedule section in their editor: every day, weekdays or the weekend, by this PC's clock, while ProxyDock runs.
- A block shows an info line, port names, chips (Run / Start with the app / Restart automatically) and a latency badge.

## Working with lines

- Click an input pin to pick up its line. **Grab a line itself and drag** to move only that line to another pin. A pin may hold several lines.
- The end nearer to where you grabbed moves, so grabbing close to the output end lets you move it to another output.
- Drop it on an empty spot to cut the line. A plain click selects it.
- Lines get thicker with the traffic per second and dots flow along lines that carry traffic. A line to Block shows a pulse for each blocked connection.
- Right-click a connection line in the log → **Show path on the canvas** to highlight the path that connection took.

## Group blocks

- Select several blocks and group them to give them a name and a colour. Collapsed, a group becomes one proxy block (expand button or double-click).
- Add ports with **Add input port / Add output port** in the group header. Grouping creates a port for each line that crosses the border. A port is a one-lane pass-through, so it costs nothing at run time.
- Right-click a group box or a collapsed group for rename, colour, collapse / expand, settings (port order, delete) and ungroup. Ungrouping keeps the lines that passed through the ports connected.
- Overlapping blocks: the selected one comes to the top. Selecting a block in a group brings the whole group up.

## Colours and info

- Right-click → **Block colour** changes the colour of several blocks at once. Groups have a colour, and lines too (a different colour for each Router or IF output; pass-through and wireless lines blend the incoming colour).
- Pass-through lanes and group ports set the colour of their outgoing line with the colour dot inside the chip.
- The latency badge is measured for the selected block or for all of them.

## Canvas keys

| Key | Action |
|---|---|
| Ctrl+Z / Ctrl+Y (Ctrl+Shift+Z) | Undo / redo |
| F2 · Ctrl+D · Delete | Rename · duplicate · delete |
| ← → | The block before / after along the links |
| ↑ ↓ | The block above / below (or another branch after ← →) |
| Ctrl+0 | Fit the view |
| Shift+wheel | Pan sideways |
| Grab a line and drag | Move only that line to another pin (cut it on an empty spot) |

---

← [Getting started](Getting-Started) · [Home](Home) · [Block types](Block-Types) →
