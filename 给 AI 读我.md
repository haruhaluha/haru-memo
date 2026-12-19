# haru memo 安装指引（写给 AI 助手）

haru memo 是「踢踢小鱼」做的 Mac 桌面小手帐：一个 App、一组桌面小组件、配套的壁纸和图标。请帮用户装好。

规矩只有三条：

- 写着「先问」的地方，等用户回答了再做。要密码或系统弹窗的地方让用户自己点。
- 只从这个仓库下载，只做下面列的事。出错就把原始报错告诉用户。
- 你不能在这台 Mac 上运行命令的话，就把每一步的命令发给用户，让他贴进「终端」，再把结果贴回给你。

## 1 下载

系统要 macOS 14 或更新（`sw_vers -productVersion`），低于就停下并告诉用户。

```bash
mkdir -p ~/Downloads/haru-memo && cd ~/Downloads/haru-memo
curl -L --retry 3 -o haru-memo.zip https://github.com/haruhaluha/haru-memo/releases/latest/download/haru-memo.zip
ditto -x -k haru-memo.zip app
get(){ curl -fL --retry 3 --create-dirs -o "$1" "https://raw.githubusercontent.com/haruhaluha/haru-memo/main/$(osascript -l JavaScript -e 'function run(a){return encodeURI(a[0])}' "$1")"; }
```

`get` 是用来单独下载仓库里一个文件的，比如 `get "icons/咖啡杯.png"`，会存到 `~/Downloads/haru-memo/` 下的同名位置。壁纸和图标不用全下，用到哪个下哪个。如果你每条命令都是新开的终端，用 `get` 之前把定义它的那一行和 `cd` 再贴一遍。GitHub 下载可能慢，耐心等。

## 2 装 App

`/Applications/haru memo.app` 已经在的话，**先问**要不要换，并让用户先退出它。

```bash
ditto ~/Downloads/haru-memo/app/"haru memo.app" "/Applications/haru memo.app"
open "/Applications/haru memo.app"
```

如果系统提示「无法验证开发者」：这个 App 没做苹果公证，属于正常。让用户到「系统设置 > 隐私与安全性」最下面点「仍要打开」。

## 3 壁纸

1. 让用户打开 https://github.com/haruhaluha/haru-memo/tree/main/previews 看四套桌面的效果图，**先问**他要哪一套，或者不换。
2. 读屏幕的原生分辨率：

```bash
system_profiler SPDisplaysDataType | grep Resolution
```

3. `wallpapers/` 按机型分文件夹（MacBook Air 13、MacBook Air 15、MacBook Pro 14、MacBook Pro 16、iMac 24、Studio Display），每个里面四张，文件名是「桌面N 名字 宽x高.jpg」。找分辨率一样的那个文件夹，只下载用户选的那一张，比如 `get "wallpapers/MacBook Pro 14/桌面2 晾在绳子上 3024x1964.jpg"`。都对不上就用宽高比最接近的；桌面1 在 `其他屏幕/` 里还有几种通用尺寸。对不上时告诉用户：晾在绳子上、洞洞板这两套的绳子和板子可能和小组件对不齐。
4. 把下好的那张拷到 `~/Pictures/haru memo/`，然后设成桌面（换成完整路径）：

```bash
osascript -e 'tell application "System Events" to tell every desktop to set picture to "/Users/用户名/Pictures/haru memo/壁纸文件名.jpg"'
```

不行就让用户在访达里右键那张图，选「设定桌面图片」。

## 4 图标（可选）

**先问**想不想换。想换就让他打开 https://github.com/haruhaluha/haru-memo/blob/main/icons/00%20图标一览.jpg 看，说出哪个图标换到哪个 App 或文件夹上。用 `get "icons/名字.png"` 下载要用的，一个一个换：

```bash
osascript -l JavaScript -e 'ObjC.import("AppKit"); function run(a){var i=$.NSImage.alloc.initWithContentsOfFile(a[0]); return $.NSWorkspace.sharedWorkspace.setIconForFileOptions(i,a[1],0)}' "图标.png 的完整路径" "/Applications/某个 App.app"
```

返回 true 就是好了。访达、废纸篓和苹果自带的 App 换不了；App 更新后图标会变回去。

## 5 小组件

这一步只能用户自己做，告诉他：右键桌面空白处，点「编辑小组件」，在左边找到 haru memo，把喜欢的拖到桌面上，照着他选的效果图摆。找不到 haru memo 就把 App 退出再打开一次。

## 6 让 AI 帮忙记事（可选）

你支持本地 MCP 的话，**先问**要不要接。服务在 App 里，不需要参数：

```json
{ "mcpServers": { "haru-memo": { "command": "/Applications/haru memo.app/Contents/Helpers/haru-memo-mcp" } } }
```

接好后用 `memo_read` 读一下今天的内容确认。之后用户说「明天下午两点加个拍视频」「把取快递勾掉」，你就能直接写进去。不支持 MCP 就跳过。

## 最后

告诉用户装了什么、换了哪张壁纸和哪些图标、跳过了什么。卸载：把「应用程序」里的 haru memo 拖进废纸篓。
