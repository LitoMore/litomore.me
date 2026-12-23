+++
title = "This Time I Told Kitty How Many Cells to Use"
date = "2026-12-23T13:16:00+08:00"

[taxonomies]
tags = ["Font", "Icons", "Simple Icons", "Terminal"]

[extra]
images = ["/og/posts/telling-kitty-how-many-cells-to-use.png"]
zh_url = "/zh/posts/telling-kitty-how-many-cells-to-use/"
+++

When I wrote [How Many Cells Should a Terminal Icon Take?][previous], I wanted to see if I could erase the letter B after the Go icon and leave Go intact.
Today I tried it twice in an unmodified copy of Kitty. On my first try, the B stayed put and Go disappeared.
I changed one digit and tried again. This time Go stayed put and the B disappeared.

<!-- more -->

[![In Kitty, erasing column 3 removes the entire Go logo. Erasing column 7 removes just the B. The vertical bar stays in column 8 in all three rows.][erase]][erase]

### Back to OSC 66

Last time I added two things to Kitty. One let the terminal measure a glyph. The other let a program ask the terminal what it had measured.
After publishing the post I [sent the proposal][issue] to Kovid Goyal, the author of Kitty.

One of the questions in [Kovid's reply][reply] was already in my post. If I SSH into a server, how is a program running over there supposed to know which font I'm using on my Mac?
I had an answer all ready. Just ask Kitty.

Who's going to ask, though?

A program that counts Go as one cell will keep counting it as one cell after I patch Kitty.
Suppose I change the program so it asks Kitty for a number before printing the icon, then uses the answer to work out where the cursor will be.
If I'm going to change the program anyway, I could give it a number and have it tell Kitty.

I already had the code for that. Remember the column of tiny, barely legible icons on the left in my screenshots? I'd used [OSC 66] to squeeze each of them into two cells.

I changed `w=2` to `w=5`.

[![Font-Aware lets patched Kitty measure Go and report five cells to the app. With Font-Provided, the app reads the suggested width from Code and sends w=5 to stock Kitty.][flow]][flow]

### Where did I get the five?

Last time Go measured 96.36 px across. At 22 px per cell, four cells weren't quite enough, so I gave it five.
That measurement was good for one particular setup. What if I switched fonts or saved the output and replayed it in a different terminal tomorrow?

Kovid suggested shipping a table of recommended widths with the font.
I didn't particularly want people to have to keep track of another file. Then I remembered the [pull request I'd opened for Simple Icons Code][code]. There was already a table in the font that I could use.

An OpenType font has a table called `hmtx`. One of the things it tells you is how far to move horizontally after drawing a glyph. That's the advance width.
In Simple Icons Code I round each advance to the nearest half em. This font has 1,200 units per em, so a half em is 600 units.

[![Each grid cell is half an em. Bluetooth spans one cell (600 units), GitHub two (1,200 units) and Go five (3,000 units).][grid]][grid]

Go advances 3,000 units. Divide by 600 and I get five cells again! It's a coincidence that the two calculations agree. They don't even always round in the same direction.
In the old experiment, a logo that was just a hair wider than four cells got five. Code would shrink it a little and center it in four.

If those are the only three icons I want in my prompt, I can read those three numbers out of the font when I build the program and bundle them with the icons.
The program at the other end of my SSH connection gets to pick how much space to use. I can even print Go twice on the same line, once in two cells and once in five. The five in the font is a suggestion.

That's why I changed the name from Font-Aware to Font-Provided. Last time Kitty measured the font on my Mac. This time the font designer supplies a recommendation and the program picks a number to send to Kitty.
I still need the right font on my Mac for the character to look like Go.

### What about my spaceship?

I left the 64-cell spaceship in [Font-Aware][aware]. I've put that proposal on hold and started a separate project called [Font-Provided][provided]. There are no Kitty patches in the new repository.

For now I want to get icons working on a single line. OSC 66 lets me request one to seven cells on that line. How much could I fit in seven?

[![Simple Icons Code 7 in stock Kitty. The left column gives every icon two cells. The right column goes from one cell for Bluetooth to seven for AMD and AMG, with five for Go.][specimen]][specimen]

Look at the last two rows. AMD and AMG both get seven cells, but AMG is noticeably shorter.
In an uncapped build of Code, AMG takes **twenty** half-em steps. To fit it into seven and keep the letters in proportion, I had to give up some height.

I added an optional build setting to [the Simple Icons Font PR][code].

```sh
SI_FONT_CODE_MAX_CELLS=7 npm run build
```

With Simple Icons 16.41.0, that shrank 145 of the 3,477 distinct icon glyphs. The default build still has no cap.
For the demo font in the screenshot I also [adjusted the vertical alignment to match Menlo][alignment]. To play with the widths, try selecting Go and then AMG in the [playground].

### The same five, twice

While looking through Powerlevel10k issues I came across [a reply from the author][p10k-comment] suggesting that someone use [`%G`][zsh] to tell Zsh how many cells a piece of the prompt takes up.

I tried these two strings with [the function Powerlevel10k uses to measure a prompt][p10k].

```zsh
$'A%{\e]66;w=5;\uEE86\a%}B'     # 2
$'A%{\e]66;w=5;\uEE86\a%5G%}B'  # 7
```

After prompt expansion, the two strings sent exactly the same bytes to Kitty. Yet the first one measured just two cells. That's the `A` and the `B`.
Zsh normally counts everything inside `%{…%}` as taking up no space. Adding `%5G` gave me back the missing five cells.

I used those two lengths to pad each prompt out to ten cells, then printed a vertical bar. I used dots for the padding so I could count them.

[![Both rows use w=5. Without %5G the measured length is two and eight dots push the bar to column 16. With %5G the length is seven, so three dots put the bar in column 11.][padding]][padding]

Count from the `A` in each row. The `B` is in column 7 both times. The first time I added eight dots because I thought I'd only used two cells. The bar ended up in column 16. The second time I added three dots and the bar landed exactly where I wanted it, in column 11.

The `w=5` is for Kitty and the `%5G` is for Zsh. I can get both fives from the same advance width.
This experiment uses just Powerlevel10k's length function. I still want to type a command long enough to wrap in a real Powerlevel10k prompt, then go back and edit it.

### One last try at erasing the B

You can try the experiment from the first screenshot without Powerlevel10k. In a [Kitty window configured for Simple Icons Code 7][setup], run these four lines in Zsh.

```zsh
printf '12345678\n'
printf 'A\033]66;w=5;\uEE86\aB|\n'
printf 'A\033]66;w=5;\uEE86\aB|\033[3G\033[X\n'
printf 'A\033]66;w=5;\uEE86\aB|\033[7G\033[X\n'
```

The last two lines differ by one digit. `\033[3G` moves the cursor to column 3 and `\033[7G` moves it to column 7. The `\033[X` that follows erases one cell at the cursor.
Count one cell for `A` and one for Go and you end up in column 3. That's inside the space I reserved for Go, columns 2 through 6. Erasing one cell there takes out the whole icon.
Try again in column 7. The `B` is gone and the bar to its right is still in column 8.

This time I knew I'd be erasing column 7 before I even printed Go.

## Links

- [How Many Cells Should a Terminal Icon Take?][previous]
- [Font-Aware Cell Widths for Terminals][aware]
- [kitty#11160][issue]
- [Simple Icons Code][code]
- [Font-Provided Cell Widths for Terminals][provided]
- [WebAssembly Playground][playground]
- [OSC 66]
- [Zsh Prompt Expansion][zsh]

[previous]: @/posts/2026-12-23-how-many-cells-should-a-terminal-icon-take.md
[aware]: https://github.com/LitoMore/terminal-font-aware-cell-widths
[issue]: https://github.com/kovidgoyal/kitty/issues/11160
[reply]: https://github.com/kovidgoyal/kitty/issues/11160#issuecomment-7977884349
[code]: https://github.com/simple-icons/simple-icons-font/pull/250
[provided]: https://github.com/LitoMore/terminal-font-provided-cell-widths
[playground]: https://litomore.github.io/terminal-font-provided-cell-widths/#code
[setup]: https://github.com/LitoMore/terminal-font-provided-cell-widths#try-it-in-kitty
[OSC 66]: https://sw.kovidgoyal.net/kitty/text-sizing-protocol/
[alignment]: https://github.com/LitoMore/terminal-font-provided-cell-widths/blob/main/docs/VERTICAL_ALIGNMENT.md
[p10k-comment]: https://github.com/romkatv/powerlevel10k/issues/2646#issuecomment-2068064146
[p10k]: https://github.com/romkatv/powerlevel10k/blob/00919c410b0b831044202028b0d77caa1a3a2f5a/internal/p10k.zsh#L305-L328
[zsh]: https://zsh.sourceforge.io/Doc/Release/Prompt-Expansion.html
[erase]: /images/terminal-icon-widths/erase.webp
[specimen]: /images/terminal-icon-widths/code.webp
[flow]: /images/terminal-icon-widths/who-decides.svg
[grid]: /images/terminal-icon-widths/half-em-grid.svg
[padding]: /images/terminal-icon-widths/prompt-width.webp
