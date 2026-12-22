+++
title = "How Many Cells Should a Terminal Icon Take?"
date = "2026-12-23"

[taxonomies]
tags = ["Font", "Icons", "Simple Icons", "Terminal"]

[extra]
images = ["/og/posts/how-many-cells-should-a-terminal-icon-take.png"]
zh_url = "/zh/posts/how-many-cells-should-a-terminal-icon-take/"
+++

Two years ago, in [Why Icons in Terminal Are Always Terrible], I used the Cloudflare, GitHub and Go icons as examples.
Go bothered me the most. How could it look so tiny next to GitHub at exactly the same font size?
Today I dug out those three icons again. This time I wanted to put a number on it. How many cells would Go need to look as tall as GitHub?

<!-- more -->

![Cloudflare, GitHub and Go take two cells each in the top row. In the bottom row they take four, two and five cells respectively.][icon-widths]

Here, the answer is **five**. I like how GitHub looks exactly the same in both rows.

I used [Simple Icons Fit] for both. When I made this font, I gave all the icons the same height.
In the top row, each icon gets two cells and shrinks proportionally if it runs out of room.
For the bottom row, I measured the outlines in the font. At a font size of 36 px, Go is about 96.36 px wide. With 22 px per cell, four cells come up just short. So Go gets five.

I spent quite a bit of that first post talking about `ambiguous characters`.
These icons use private-use code points, whose [East Asian Width][Unicode East Asian Width] defaults to Ambiguous.
Checking “ambiguous characters are double-width” in my terminal takes me from one cell to two. How would the terminal know that one of these private-use characters is more than twice as wide as another?
Last time I got around this by displaying images with `imgcat`. This time I started [Font-Aware Cell Widths for Terminals] to see if I could get the bottom row just by typing the characters.

### Type a B after the icon

Something funny happened while I was trying out Simple Icons Fit.
Sometimes I could see the entire icon, but when I dragged my mouse across it, only two cells lit up.
With enough blank space after the icon, a screenshot would have convinced me I'd fixed it. How far the ink reaches and how much room the terminal reserves are two different things.

So this time I put a letter on each side of the icon, without any spaces.

```sh
printf 'A\uEA76B\n'
```

In this font, `U+EA76` is the AMD wordmark. That's three characters on the entire line. Which column should `B` land in?

[![At the same font size, AMD and AMG shrink to two cells on the left. On the right they take seven and seventeen cells, with B immediately after each wordmark.][wordmarks]][wordmarks]

I patched [Kitty] to add a setting called `auto_glyph_width`. It's off by default.
Here's how I'd turn it on for just AMD and AMG.

```conf
symbol_map U+EA76,U+EA7A Simple Icons Fit
auto_glyph_width U+EA76,U+EA7A
```

The first line tells Kitty which font to use. The second tells it which characters to measure.
At the settings above, AMD is 150.9 px wide. That works out to 6.86 cells, so Kitty gives it seven and centers the ink.
`A` is in column 1, AMD occupies columns 2 through 8 and `B` lands in column 9.

Now if I drag across just the middle of AMD, all seven cells light up. I get a single `U+EA76` on the clipboard.
With wrapping on, if there are only four cells left on the line, the whole wordmark moves to the next one.

Try picking AMG in [Width lab] and switching **OSC 66 width** from **2** to **Auto**. Watch where the `B` goes.
The browser demo uses WebAssembly to measure font outlines and simulate the layout. To try selecting and copying in a real terminal, build the fork and run `./demo.command --original`.
That `--original` matters. Leave it out and the demo uses Simple Icons Caps, which I sized to match Menlo's capital letters. The same two code points now take six and thirteen cells.

### Who tells the shell?

Kitty now knows that `B` is in column 9. What happens if I want to change it to a `C` in my shell?
If my line editor calls `wcwidth()` and gets one cell for AMD, it'll move the cursor to column 3 to write the `C`.
Where's column 3? Right inside AMD. I just erased the logo and the `B` is still sitting there in column 9.

[![In Kitty, padding with wcwidth() puts the dividers out of alignment and redrawing END erases AMD. Querying the widths keeps the dividers aligned and the wordmark intact.][query-screenshot]][query-screenshot]

Here's a little experiment I put together in Kitty. The icons already look right on both sides.
Each icon gets a 19-column field followed by a vertical bar. On the left, the program thinks AMD takes up one cell and pads it with 18 spaces. It only needed 12, so the bar ends up six columns too far to the right.
Try selecting AMD in [Query] and clicking **Redraw** to replace `END` with `NEW`. See which characters stick around.

Kitty already has [OSC 66]. An application can say “give me three cells for this one,” and my patch honors that even when automatic measurement is on.
But what number should I send if I just want the icon at its natural proportions? My program might be running on the other end of an SSH connection with no idea which fonts I have on my Mac.

So I added an experimental [Glyph Width Query] to let the application ask the terminal before writing anything.

```python
from demo.glyph_width import Terminal

terminal = Terminal()
print(terminal.glyph_widths(["A", "中", "\uea76", "\uea7a"]))
# [1, 2, 7, 17]
```

One round trip covers all four characters and leaves the screen untouched.
The `CPR verified` line near the bottom of the screenshot is my way of checking the answer. I actually print the characters, ask Kitty for the cursor position before and after each one, and compare the difference with the numbers I got back.

Of course, the shell still has to ask. An editor that relies on its own width estimates will keep doing so after I patch Kitty. Put tmux in the middle and there's another grid to keep in sync.
That's why I've only enabled measurement for a handful of characters. Both patches are still in my fork, and the [RFC] is a draft. I haven't submitted anything upstream yet.

### Then I drew a spaceship

If AMG can take up seventeen cells, could I fill an entire row with one character?

[![The 64-column Starfall ship uses one character per row for the first three rows. Six characters form the cyan engine on the left. Its three states are shown below.][game-grid]][game-grid]

Here's the ship I drew for [Starfall]. Each box is one character. The first three rows each have a single character spanning all 64 columns.
When I got to the cyan engine on the left, I deliberately split each row into five characters, taking up `4 + 10 + 17 + 19 + 14` columns.

Why split them up again? Because I wanted to shoot out that engine.

Select the left engine in row 9 and switch between **Online**, **Damaged** and **Offline**.
The code point changes from `U+E47D` to `U+E489` to `U+E495`. It stays in columns 5 through 14 the whole time.
I can take out the entire left engine by replacing six characters without moving the hull a single cell.

Two years ago I ended my post wishing I could have those three icons inline in my terminal, all at the same height.
Looking back, I left out one little detail.

I'd like to delete the `B` after Go and still have Go.

## Links

- [Why Icons in Terminal Are Always Terrible]
- [Simple Icons Fit]
- [Unicode East Asian Width]
- [Font-Aware Cell Widths for Terminals]
- [Kitty]
- [Width lab]
- [Query]
- [OSC 66]
- [Glyph Width Query]
- [RFC]
- [Starfall]

[Why Icons in Terminal Are Always Terrible]: @/posts/2024-10-25-why-icons-in-terminal-are-always-terrible.md
[Simple Icons Fit]: https://github.com/LitoMore/terminal-font-aware-cell-widths/blob/main/Resources/SimpleIcons-Fit.otf
[Unicode East Asian Width]: https://www.unicode.org/reports/tr11/#Unassigned
[Font-Aware Cell Widths for Terminals]: https://github.com/LitoMore/terminal-font-aware-cell-widths
[Kitty]: https://github.com/LitoMore/terminal-font-aware-cell-widths#try-the-patched-kitty
[OSC 66]: https://sw.kovidgoyal.net/kitty/text-sizing-protocol/
[Width lab]: https://litomore.github.io/terminal-font-aware-cell-widths/#width
[Glyph Width Query]: https://github.com/LitoMore/terminal-font-aware-cell-widths/blob/main/docs/GLYPH_WIDTH_QUERY.md
[Query]: https://litomore.github.io/terminal-font-aware-cell-widths/#query
[Starfall]: https://litomore.github.io/terminal-font-aware-cell-widths/#starfall
[RFC]: https://github.com/LitoMore/terminal-font-aware-cell-widths/blob/main/docs/PROPOSAL.md
[icon-widths]: /images/terminal-icon-widths/fit.svg
[wordmarks]: /images/terminal-icon-widths/wordmarks.png
[query-screenshot]: /images/terminal-icon-widths/query.png
[game-grid]: /images/terminal-icon-widths/game-grid.png
