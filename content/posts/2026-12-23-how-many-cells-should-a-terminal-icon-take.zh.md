+++
title = "终端里的图标该占几格？"
date = "2026-12-23"

[taxonomies]
tags = ["Font", "Icons", "Simple Icons", "Terminal"]

[extra]
images = ["/og/posts/how-many-cells-should-a-terminal-icon-take.png"]
en_url = "/posts/how-many-cells-should-a-terminal-icon-take/"
+++

两年前写[《为什么终端里的图标总是显示不好》]的时候，我拿 Cloudflare、GitHub 和 Go 的图标举了个例子。
当时我最不满意的就是 Go，明明跟 GitHub 用了一样的字号，怎么看起来就剩下那么一丁点儿了？
今天我又把这三个图标找了出来。如果想让它们看起来一样高，得给 Go 留几格？

<!-- more -->

![上排三个图标各占两格，下排按字形宽度分配，Cloudflare 占四格，GitHub 占两格，Go 占五格][icon-widths]

在这张图里，答案是 **5 格**。有意思的是，GitHub 两次看起来一模一样。

上下两排用的都是 [Simple Icons Fit]。做这套字体的时候，我已经把图标处理成等高的了。
上面一排给每个图标留了两格，放不下就等比缩小。
下面一排我直接量了字体里的轮廓。字号设成 36 px，Go 的图标有大约 96.36 px 宽，每格 22 px，四格还差一点儿，只好给它五格。

上一篇里我花了不少篇幅讲 `ambiguous characters`。
这几个图标用的都是 Unicode 私用区里的码位，它们的[东亚宽度属性][Unicode East Asian Width]默认是 Ambiguous。
可就算我把终端里的「ambiguous characters are double-width」勾上，也只是把一格换成了两格。终端怎么知道同样是私用区里的字符，Go 比 GitHub 宽了一倍还多呢？
当时我用 `imgcat` 直接显示图片，绕过了这个问题。这次做 [Font-Aware Cell Widths for Terminals]，我想试试能不能就用字体把下面那一排打出来。

### 在图标后面打一个 B

我在试 Simple Icons Fit 的时候遇到过一个挺有意思的现象。
有时候整个图标都显示出来了，用鼠标去选，却只能选中两格。
如果图标后面刚好是一片空白，光看截图我还真觉得问题已经解决了。图标能画多宽，跟终端实际给它留了几格，是两回事。

所以这次我在图标前后各加了一个字母，中间一个空格也不留。

```sh
printf 'A\uEA76B\n'
```

`U+EA76` 在这套字体里是 AMD 的图标。整行就三个字符。你觉得 `B` 应该出现在第几列？

[![同样的字号下，左边把 AMD 和 AMG 都缩进两格，右边分别给了七格和十七格，B 紧跟在图标后面][wordmarks]][wordmarks]

我给 [Kitty] 打了个补丁，加了一个默认关闭的配置项 `auto_glyph_width`。
比如我只想让 Kitty 量一下 AMD 和 AMG，就可以这么写。

```conf
symbol_map U+EA76,U+EA7A Simple Icons Fit
auto_glyph_width U+EA76,U+EA7A
```

第一行告诉 Kitty 用哪个字体，第二行告诉它要量哪些字符。
在上面这组参数下，AMD 宽 150.9 px，算下来是 6.86 格。Kitty 给它分了 7 格，把图标居中放进去。
`A` 在第 1 列，AMD 占第 2 到第 8 列，`B` 就在第 9 列。

这时候再用鼠标去选，哪怕只在 AMD 中间划一下，整整 7 格都会被选中，复制出来只有一个 `U+EA76`。
如果这一行只剩 4 格，开着自动换行的话，整个 AMD 都会跑到下一行。

你也可以在 [Width lab] 里选 AMG，把 **OSC 66 width** 从 **2** 切到 **Auto**，看看 `B` 跑到了哪儿。
网页版用 WebAssembly 量字体轮廓，模拟了这个过程。要试试在终端里选中和复制，可以在编译好这个 fork 后运行 `./demo.command --original`。
这里的 `--original` 还挺重要的，去掉它，demo 默认用的是另一套按 Menlo 大写字母高度做的 Simple Icons Caps。同样两个码位，原本的 7 格和 17 格就变成了 6 格和 13 格。

### 谁来告诉 shell？

现在 Kitty 知道 `B` 在第 9 列了。那我要在 shell 里把这个 `B` 改成 `C` 呢？
如果负责编辑这行文字的程序用 `wcwidth()` 算出来 AMD 只占一格，它就会把光标移到第 3 列去写 `C`。
第 3 列在哪儿？在 AMD 里面。结果 AMD 被擦掉了，`B` 还好好地待在第 9 列。

[![Kitty 中左边按 wcwidth() 补空格，表格的竖线错开了，重写 END 时 AMD 消失了。右边先查询宽度，竖线对齐，AMD 也保留了下来][query-screenshot]][query-screenshot]

上图是我在 Kitty 里做的一个小实验。左右两边的图标其实都已经显示对了。
表格里给图标留了 19 格，后面跟一条竖线。左边的程序觉得 AMD 占一格，就补了 18 个空格。实际上只需要补 12 个，所以竖线往右多跑了 6 格。
在 [Query] 里选 AMD，再点一下 **Redraw**，还可以试试把 `END` 改成 `NEW`，看看哪几个字符留了下来。

Kitty 已经有 [OSC 66]，应用可以直接告诉终端「这次给我留 3 格」。在我的补丁里，这个要求也会优先于自动测量。
可如果我想按当前字号和图标原来的比例显示，这个数字该填几呢？程序可能跑在 SSH 的另一头，连我本地用的是什么字体都不知道。

于是我又写了一个实验性的 [Glyph Width Query]，让应用在输出之前先问一下终端。

```python
from demo.glyph_width import Terminal

terminal = Terminal()
print(terminal.glyph_widths(["A", "中", "\uea76", "\uea7a"]))
# [1, 2, 7, 17]
```

这四个字符一次就能问完，查询本身也不会动到屏幕上的内容。
上图里的 `CPR verified` 是我反过来做的验证。我把每个字符实际打印一遍，让 Kitty 在打印前后各报告一次光标位置，看看差值和刚才问到的数字能不能对上。

当然，shell 还得愿意问才行。只给 Kitty 打补丁，原来用 `wcwidth()` 的程序还是会把光标移到第 3 列。中间再套一层 tmux，又多了一份要对齐的网格。
所以我只给几个指定的字符开了自动测量。目前这两个补丁都还在我自己的 fork 里，[RFC] 也是草稿，还没提交到 Kitty 上游。

### 然后我画了一艘飞船

既然 AMG 一个字符可以占 17 格，那我能不能用一个字符画满一整行？

[![Starfall 的飞船宽 64 格，前三行每行只有一个字符。青色的左引擎由六个字符组成，下方是它的三种状态][game-grid]][game-grid]

这是我给 [Starfall] 画的飞船。图里每个框是一个字符。最上面三行，每行都只有一个字符，各占 64 格。
到了左边青色的引擎这里，我又特意把每行拆成了五个字符，分别占 `4 + 10 + 17 + 19 + 14` 格。

为什么又要拆开呢？因为我想把这个引擎打坏。

你可以点一下第 9 行的左引擎，在 **Online**、**Damaged** 和 **Offline** 之间切换。
码位从 `U+E47D` 变成了 `U+E489`，再变成 `U+E495`，始终占着第 5 到第 14 列。
这样换掉六个字符就能把整个左引擎打坏，旁边的机身一格都不用挪。

两年前我在文章结尾说，希望有一天能在终端里用上那三个等高的行内图标。
现在回头看，我还少写了一个要求。

删掉 Go 后面的那个 `B`，Go 得还在。

## Links

- [《为什么终端里的图标总是显示不好》]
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

[《为什么终端里的图标总是显示不好》]: @/posts/2024-10-25-why-icons-in-terminal-are-always-terrible.zh.md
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
