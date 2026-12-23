+++
title = "这次，换我告诉 Kitty 该留几格"
date = "2026-12-23T13:16:00+08:00"

[taxonomies]
tags = ["Font", "Icons", "Simple Icons", "Terminal"]

[extra]
images = ["/og/posts/telling-kitty-how-many-cells-to-use.png"]
en_url = "/posts/telling-kitty-how-many-cells-to-use/"
+++

写[《终端里的图标该占几格？》][previous]的时候，我就想试试，能不能只删掉 Go 图标后面的字母 B，把 Go 留下来？
今天我在没打过补丁的 Kitty 里试了两遍。头一回，B 还在，Go 倒是没了。
第二回我只改了一个数字，Go 还在，B 没了。

<!-- more -->

[![原版 Kitty 里，擦第 3 列会把整个 Go 擦掉，擦第 7 列才会擦掉 B。最右边的竖线一直在第 8 列][erase]][erase]

### 绕了一圈，又回到 OSC 66

上篇为了搞清楚 Go 该占几格，我给 Kitty 加了两个功能。一个让终端量字形，另一个让程序去问终端刚才量出来是多少。
写完文章，我把[这个提案][issue]发给了 Kitty 的作者 Kovid Goyal。

[Kovid 回了我一段话][reply]。其中有一点我之前其实已经写到了。假如我 SSH 到一台服务器上，跑在那头的程序怎么知道我 Mac 上用的是什么字体？
我当时的答案是，问一下 Kitty 呗。

可是谁去问呢？

原来把 Go 算成一格的程序，给 Kitty 打完补丁，它还是算一格。
如果我已经动手改这个程序，让它在输出之前先问一遍 Kitty，再拿回答去算光标的位置，那我也可以直接给它一个数，让它把这个数告诉 Kitty。

这件事 Kitty 早就能做了。上篇截图里，左边那一列小得看不清的图标，就是我用 [OSC 66] 硬塞进两格里的。

我把 `w=2` 改成了 `w=5`。

[![Font-Aware 里，应用问 Kitty，Kitty 量出 Go 占五格。Font-Provided 里，应用读取字体的建议宽度，再把 w=5 发给原版 Kitty。][flow]][flow]

### 这个 5 是哪儿来的？

上篇我量了一下 Go，宽 96.36 px。每格 22 px，四格放不下，只好留五格。
换台电脑、换个字体，或者把刚才的输出存下来，明天在别的终端里放一遍，当时量出来的数字就未必合适了。

Kovid 建议，做字体的时候可以顺便附一张表，告诉应用每个图标建议占几格。
我不太想让用字体的人再管一份文件。正好我之前给 Simple Icons Font 提过一个 [Code 字体的 PR][code]，里面已经有这么一张表了。

OpenType 字体里的 `hmtx` 记着画完一个字，接下来横着走多远。这个距离叫 advance width。
在 Simple Icons Code 里，我把它取整到最接近的半个 em。一个 em 有 1,200 个字体单位，半个就是 600。

[![每格半个 em。Bluetooth 的 600 个字体单位占一格，GitHub 的 1,200 个单位占两格，Go 的 3,000 个单位占五格。][grid]][grid]

Go 的 advance width 是 3,000，除以 600，又是五格。这个巧合还挺容易让人误会的。两套算法连取整的方向都不一定一样。
上次四格多一点也得留五格。这次如果图标宽四格多一点，Code 可以把它等比缩小，居中放进四格里。

假如我只打算在提示符里用这三个图标，打包程序的时候就可以把这三个数读出来，跟图标一起带走。
SSH 那头的程序可以自己决定这次用几格。比如同一行里，我完全可以把同一个 Go 打两遍，一次给两格，一次给五格。字体里的 5 只是个建议。

这也就是我把项目名字里的 Font-Aware 换成 Font-Provided 的原因。上次是 Kitty 看着我装的字体量出一个数，这次是做字体的人把建议写进去，用字体的程序挑好一个数，再告诉 Kitty。
至于我这边的字体选没选对，看到的究竟是不是 Go，那又是另一回事了。

### 我的飞船怎么办？

上篇那艘占 64 格的飞船，我先把它留在了 [Font-Aware][aware] 里。
我给这个仓库挂了个暂时搁置的说明，另外开了一个 [Font-Provided][provided]。新仓库里没有 Kitty 补丁。

这次我只想把单行图标这件事做好。OSC 66 在一行里能显式指定的宽度是 1 到 7 格，正好试试七格够不够用。

[![Simple Icons Code 7 在原版 Kitty 中的对比。左栏统一占两格，右栏从 Bluetooth 的一格到 AMD 和 AMG 的七格，Go 占五格][specimen]][specimen]

看最后两行。AMD 和 AMG 都占了七格，AMG 明显矮了一截。
在没设上限的 Code 里，AMG 要占 20 个半 em。要把它塞进七格，又不想把字压扁，就得连高度一起缩。

我给 [Simple Icons Font 的 PR][code] 加了个可选的构建参数。

```sh
SI_FONT_CODE_MAX_CELLS=7 npm run build
```

拿 Simple Icons 16.41.0 跑了一遍，3,477 个不同的图标字形里，有 145 个因为这个上限又缩小了一些。默认构建还是不限宽。
上面截图里的演示字体还单独[按 Menlo 的比例调过上下位置][alignment]。如果你只想看看宽度变化，可以直接在[网页版][playground]点一下 Go，再点一下 AMG。

### 同一个 5，写了两遍

翻 Powerlevel10k 的 Issue 时，我看到[作者给另一个用户的回复][p10k-comment]。他建议用 Zsh 的 [`%G`][zsh]，告诉 shell 一段特殊输出实际占了几格。

我拿 [Powerlevel10k 算提示符长度的函数][p10k] 试了两行。

```zsh
$'A%{\e]66;w=5;\uEE86\a%}B'     # 2
$'A%{\e]66;w=5;\uEE86\a%5G%}B'  # 7
```

把这两行当作提示符展开，发到 Kitty 的字节一模一样。可第一行算出来只有两格，刚好是 `A` 和 `B`。
中间的东西包在 `%{…%}` 里，Zsh 默认不把它算进去。加上 `%5G`，这五格才回来了。

我照着这两个数字，把提示符补到十格，再画一根竖线。为了方便数，我把补的空格换成了点。

[![两行都用了 w=5。少了 %5G 时，程序只算出两格，补了八个点，竖线跑到第 16 列。加上 %5G 后算出七格，补三个点，竖线落在第 11 列。][padding]][padding]

从右边的 `A` 开始数，两行的 `B` 都在第 7 列。倒是那根竖线跑了。
第一行以为自己只用了两格，一口气补了八个点，竖线就跑到了第 16 列。第二行只补了三个点，竖线刚好落在第 11 列。

所以 `w=5` 是写给 Kitty 看的，`%5G` 是写给 Zsh 看的。这两个 5 都可以从 Go 的 advance width 算出来。
这张图里我只用到了 Powerlevel10k 的计宽函数。真在 Powerlevel10k 里敲一条长到换行的命令，再回头编辑，得留着下一次试。

### 最后再擦一次

开头那张图倒是不用装 Powerlevel10k 就能试。在[配好 Simple Icons Code 7 的 Kitty][setup] 里，用 Zsh 跑这几行就行。

```zsh
printf '12345678\n'
printf 'A\033]66;w=5;\uEE86\aB|\n'
printf 'A\033]66;w=5;\uEE86\aB|\033[3G\033[X\n'
printf 'A\033]66;w=5;\uEE86\aB|\033[7G\033[X\n'
```

最后两行只差一个数字。`\033[3G` 把光标放到第 3 列，`\033[7G` 放到第 7 列，后面的 `\033[X` 擦掉光标所在的一格。
如果把 Go 当成一个普通的单格字符，数完 `A` 和 Go，接下来就是第 3 列。可我给 Go 留了第 2 到第 6 列，往第 3 列里一擦，整个图标都没了。
再试一次，擦第 7 列。`B` 没了，右边那根竖线还在第 8 列。

这次我还没把 Go 打出来，就已经知道该去第 7 列擦了。

## Links

- [《终端里的图标该占几格？》][previous]
- [Font-Aware Cell Widths for Terminals][aware]
- [kitty#11160][issue]
- [Simple Icons Code][code]
- [Font-Provided Cell Widths for Terminals][provided]
- [WebAssembly Playground][playground]
- [OSC 66]
- [Zsh Prompt Expansion][zsh]

[previous]: @/posts/2026-12-23-how-many-cells-should-a-terminal-icon-take.zh.md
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
[flow]: /images/terminal-icon-widths/who-decides.zh.svg
[grid]: /images/terminal-icon-widths/half-em-grid.svg
[padding]: /images/terminal-icon-widths/prompt-width.webp
