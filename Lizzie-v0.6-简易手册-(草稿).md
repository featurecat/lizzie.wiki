# 新特性

- 支持显示sgf评论，可按T切换显示评论面板
- 支持读取/写入sgf分支以及更多属性(TR, SQ, CR, MA, LB, MN, AW/AB/AE等)
- 支持配置并切换多引擎权重文件，下面是个简单的配置样例
	"engine-command": "./leelaz --gtp --lagbuffer 0 --weights %network-file",
	"engine-command-list": [
	"./leelaz --gtp --lagbuffer 0 --weights leelaz_172_b1c",
	"./leelaz --gtp --lagbuffer 0 --weights human_best",
	"./leelaz --gtp --lagbuffer 0 --weights elf_1_62b",
	"./leelaz --gtp --lagbuffer 0 --weights leelaz_157_d35"
	],
- 支持自定义主题，可以更改相关图片、字体及配色，具体使用可参考官方提供的样例主题: 'yasnaya' by @ParmuzinAlexander
- 支持将胜率等信息写入sgf评论中，可在配置文件通过新选项"append-winrate-to-comment"打开
- 支持仅显示最近手数：可按M键切换显示
- 支持鼠标点击分支面板中的节点跳转到对应手数
- 支持在胜率曲线面板显示胜率变化条：按Ctrl+W切换大胜率面板显示
- 支持一些新的快捷键，具体可见下面快捷键列表
- 支持使用不同的颜色来显示每一步手数的变化，具体可参考下面配置说明及样例配置文件<https://github.com/zsalch/lizzie/releases/download/v0.5%2B/config.txt.sample.Windows.Official-0.6.zip>：按Y可切换显示
- 支持自动检测文件编码，现在可以自动读取各种文字的sgf/gib文件
- 支持在分支中显示新的手数，即分支从1开始显示
- 增强了分支显示
- 修正了让子棋时错误的胜率显示
- 修正了变化图时死子的显示
- 修正了一些显示问题
- 允许用户配置是否显示边框，配置关闭，可通过配置'show-border'打开
- 增加了动态贴目显示 by @alreadydone

# 新的配置选项 （括号中为默认值）

## 支持config.txt
- show-border(false): 显示边框
- only-last-move-number(0-显示所有手数): 只显示最近手数
- new-move-number-in-branch(true): 分支中使用新的手数
- large-winrate(false): 切换大胜率面板
- show-blunder-bar(true): 显示胜率变化条
- weighted-blunder-bar-height(false): 加权显示胜率变化条高度，即变化在50%以下时放大显示，50%以上缩小显示
- dynamic-winrate-graph-width(false): 动态调整胜率宽度，这在显示sgf，可以更清楚地看到胜率
- show-comment(true): 显示评论面板
- show-dynamic-komi: 显示动态贴目 by @alreadydone
- append-winrate-to-comment(false): 保存胜率等信息到sgf评论中
- show-coordinates(false): 显示坐标

## 支持config.txt 及主题配置文件 theme.txt
- black-stone-image: 黑棋图片
- white-stone-image: 白棋图片
- board-image: 棋盘图片
- background-image: 背景图片
- font-name: 通用字体
- ui-font-name: 界面字体
- winrate-font-name: 胜率相关字体
- solid-stone-indicator(false): 使用实心圆显示当前手数
- shadow-size(100): 棋子阴影大小
- winrate-stroke-width(3): 胜率线宽
- winrate-line-color(Green): 胜率线色
- winrate-miss-line-color(Blue.darker): 缺失胜率线色
- blunder-bar-color(255, 0, 0, 150): 胜率变化条色
- minimum-blunder-bar-width(3): 最小的胜率变化条宽
- comment-background-color(0, 0, 0, 200): 评论面板背景色
- comment-font-size(最小-16): 评论字体大小
- comment-font-color(White): 评论字体颜色
- node-color-mode(0): 切换节点颜色显示 (所有节点 -> 只显示黑棋颜色 -> 只显示白棋颜色)
- blunder-winrate-thresholds: 胜率变化阈值设置
- blunder-node-colors: 胜率变化颜色设置
- show-comment-node-color(true): 是否显示评论节点颜色
- comment-node-color(Blue.brighter): 评论节点颜色


# 新的快捷键

- D - 显示贴目 by @alreadydone
- M - 显示手数: [不显示] -> [显示所有手数] -> [只显示最近的手数]
- T - 显示评论面板
- Y - 切换节点颜色显示 (所有节点 -> 只显示黑棋颜色 -> 只显示白棋颜色)
- Ctrl+0 - 切回默认引擎
- Ctrl+(1-9) - 切换引擎
- Ctrl+W - 放大胜率曲线面板
- Ctrl+T - 显示评论节点颜色
- Ctrl+Left - 跳转到分支起点
- Ctrl+Home - 清空面板
- Ctrl+Shit+Up/Down - 跳转到上/下一带评论节点