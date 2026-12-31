# 德州扑克赛事计分大屏 · Poker Scoreboard

单文件 HTML 赛事计分大屏：零依赖、零构建，双击即开，专为大屏投屏与手机横屏使用设计。

- 在线访问（GitHub Pages）：https://jason6515.github.io/poker-scoreboard/
- GitHub：https://github.com/jason6515/poker-scoreboard
- Gitee 镜像：https://gitee.com/jasonzhong1996/poker-scoreboard
- 单文件交付物：[`index.html`](./index.html)（与 [`poker-scoreboard.html`](./poker-scoreboard.html) 内容完全一致）

## 功能

**大屏（1920×1080 设计稿，等比缩放）**
- 左侧：参赛人数、总筹码、平均筹码、初始筹码、重购、买入、剩余选手、奖励圈进度
- 中间：当前盲注级别（SB / BB / Ante）、下一级别预览、倒计时
- 右侧：奖励分配（门票 / 积分 / 占池比例），动态奖励触发状态
- 顶部：赛事名称、主题色标签、实时时钟

**动态奖励（两种模式）**
- **按奖池比例（pool）**：奖池 = 基数 × 比例%，保底 = 各名次固定奖励 + 参赛奖励；增量按「比例 / 平均 / 几何递减」分配到各名次，向下取整、余数从冠军起补，合计恒等于奖池
- **按人数查表（table）**：内置 9~24 人奖励表（门票照发），支持逐格手改、加档、删档、加/减名次；「按比例填表」可一键按百分比生成整表
- 任何名次 **最低 1 票**，不会出现 0 票
- 大屏与设置面板预览共用同一套计算，数值永远一致

**多端**
- 手机竖屏 / 横屏自适应，触屏步进器随控制台出现，横屏投屏全屏可用
- 全屏、暂停、级别切换、人数/重购增减、主题切换等控制台操作
- 数据保存在浏览器 `localStorage`，刷新不丢；旧版本存档自动迁移

## 使用

1. 下载 `index.html`，双击用浏览器打开（`file://` 直接可用，无需服务器）
2. 点击底部「设置」配置赛事名称、买入门票、初始筹码、盲注结构、奖励表与动态奖励
3. 投屏时按 `F11` / 全屏按钮进入全屏；手机横屏可直接访问在线链接

## 文件说明

| 文件 | 说明 |
| --- | --- |
| `index.html` | GitHub Pages 入口，与 `poker-scoreboard.html` 字节级一致 |
| `poker-scoreboard.html` | 原始文件名交付物 |
| `scripts/push-all.sh` | GitHub + Gitee 双推脚本（macOS / Linux / Git Bash） |
| `scripts/push-all.bat` | Windows 入口，内部调用上面的 sh 脚本 |
| `.gitignore` | 忽略本地验证脚本、截图与缓存目录 |
| `.gitattributes` | 固定 `.sh` 为 LF、`.bat` 为 CRLF |

## 双远端同步（GitHub + Gitee）

远端 `all` 配了两个 `pushurl`，一次推送同时更新两边：

```bash
git push all            # 推送当前分支到 GitHub 与 Gitee
git push all main       # 指定分支
```

新 clone 的仓库没有 `all` 远端（远端配置只存在本地），直接跑脚本即可幂等修复并推送：

```bash
bash scripts/push-all.sh          # Git Bash / macOS / Linux
scripts\push-all.bat              # Windows 双击或命令行
```

脚本行为：重建 `origin`（GitHub）、`gitee`（Gitee）、`all`（双 pushurl），设置 `push.default=current`，执行 `git push all`，最后 `git fetch --all --prune` 刷新跟踪引用。

> 注意：提交邮箱不要用 GitHub 的带编号隐私邮箱（如 `xxx@users.noreply.github.com`），Gitee 的隐私邮箱钩子会拒绝推送；本仓库统一使用 `jason@users.noreply.github.com`。

## 技术说明

- 纯 HTML + 内联 CSS / JS，无外部资源、无网络请求、无第三方依赖
- 画布采用 `#vp > #stage(1920×1080) > .app` 三层等比缩放，任意分辨率不拉伸不变形
- 计时器与渲染分离，动态奖励计算为微秒级，长时间运行不卡顿
