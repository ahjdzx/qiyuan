# 棋乐园 - 三款桌面棋类游戏的合集入口页
纯静态 HTML + 内联 CSS（无脚本、无构建、无依赖）+ GitHub Pages

<directory>
index.html - 唯一的源文件：标题、三张游戏卡片、页脚。样式内联，不引外部资源
</directory>

<config>
.github/workflows/deploy.yml - 推送 main 后：把仓库根目录原样发布到 GitHub Pages
README.md - 给人看的简介与线上地址
PRODUCT.md - 产品事实：给谁用、做什么、必须守住的约束。改文案前先读它
</config>

<law>
系列是一个环：本页用绝对地址链到三个游戏；三个游戏左上角的朱印用绝对地址链回 https://ahjdzx.github.io/qiyuan/ 。楚河汉界另有 Cloudflare 镜像，所以两边都不用相对路径。
加一款游戏：本页加一张卡片，新游戏的朱印链回本页，README 和 PRODUCT.md 同步改。
本页只做入口，不放设置、不放统计。游戏内的「大人用的设置」由各游戏自己管。
发布目录就是仓库根目录：根目录下的文件（含本文件和 PRODUCT.md）都会公开到 Pages。
</law>

<siblings>
姊妹仓库都在 ~/work/src/github.com/ahjdzx/：shachang-dianbing（军棋，共用代码的标准）、chuhe-hanjie（象棋）、weiqi（围棋）。
本页的配色定数（--ink、--muted、--gold、--line、--lacquer、--kai、--ease）取自游戏的 src/ui/style.css，改色时以 shachang-dianbing 为准。
</siblings>

[PROTOCOL]: Update this header on change, then check CLAUDE.md
