# 更新日志

## v2.4.0 — 2026-12-14

### 适配

- WorkBuddy 5.13 改为版本目录布局：安装根目录只剩启动器，应用在 `versions\<版本>\resources\app.asar.unpacked`。`resolve_install()` 现在会从启动器根目录解析到实际版本目录：优先 `activation.record` 标记为 `healthy` 的版本，其次取版本号最高的完整目录；`-i` 直接传根目录也能识别；`--save-path` 记根目录，升级后仍能跟到新版本。
- L3 闸门文件改为按内容发现：5.13 起 `dist-server` 拆成数字命名的 chunk（如 `3954.cjs`），固定文件名清单找不到。现在递归扫描 `cli\dist` 与 `dist-server` 下含闸门函数的脚本。5.13.1 实测命中 `codebuddy-lite-wb.mjs` 与 `3954.cjs`，5 个注入点的正则均未变化。
- 面板：操作请求失败时提示面板服务可能已停止及重启方法，不再只显示 `TypeError: Failed to fetch`。

### 验证

- 5.13.1 实测：L1 14 处、L2 2 处、L3 10 处（2 文件 × 5 闸门）、L4 9 处、L5 4 份过时缓存，错误 0，回读全部就绪。
- 自测新增版本目录夹具：healthy 优先、记录缺失回退最高版本、启动器根目录解析、数字 chunk 发现与注入。

## v2.3.1 — 2026-11-13

### 修正

- WorkBuddy 装在非系统盘（如 `D:\Program Files\WorkBuddy`）时，`apply` 直接报「内部错误：ValueError: Paths don't have the same drive」。原因是提权判定用 `os.path.commonpath` 比较不同盘符的路径。现在跨盘按「不受系统 UAC 保护」处理，正常落盘，并补了对应回归用例。

## v2.3.0 — 2026-11-05

### 合并

- 并入 #2（作者 danlingdan）：写入受阻时按目录预检并汇总成一段，不再 18 个文件各刷一行；权限提示只出现一次；全部失败时不再打印「提示词靶点全部已是最新」与自证；面板显示安装目录写入状态与提权结论。

### 新增

- 自动提权：安装目录位于 `%ProgramFiles%` 时，`apply` / `onekey` 通过 UAC 重跑原命令，等待管理员进程结束并透传其退出码；面板点击操作同样处理。
- `--no-elevate`：关闭自动提权，只以当前权限执行。

### 修正

- 回读核对不再因写入列表为空而跳过；未生效项计入错误数与退出码。
- `--restart` 仅在无错误时执行，避免写入失败还去重启客户端。

## v2.2.0 — 2026-11-05

该版先于 #2 合并发布；其写入失败处理已在 v2.3.0 中按「先并入 #2、再叠加提权」重做。

### 新增

- `apply` / `onekey` 在 `%ProgramFiles%` 安装下自动请求 UAC：以 `runas` 重跑原命令，等待管理员进程结束并透传其退出码。面板触发时同样处理，并回报退出码。
- `--no-elevate`：禁止自动提权，只以当前权限执行。

### 修正

- 备份 `.unlockbak` 失败后仍会继续写入，可能在无备份的情况下改掉客户端文件。现在备份失败即跳过该文件，原文件不动。
- L1/L2/L4、L3 闸门与网页过滤全部写入失败时，仍输出「提示词靶点全部已是最新」并以 0 退出，结尾按「完成」收尾。现在失败汇总为「未完成」、返回 1，且写入列表为空时也执行回读核对。
- 权限错误一律提示「以管理员身份运行」。现在先判断当前是否已提权：已提权仍失败时，改为指向目录安全权限、所有者与安全软件拦截。
- Web 过滤写入未捕获异常，会把整个 `apply` 打断。

### 变更

- 回读核对发现的未生效项计入错误数与退出码。
- `--restart` 与「请完全退出 WorkBuddy」提示仅在无错误时出现。
- 新增回归用例：备份失败保护、错误退出码、提权分支与 UAC 调用参数、管理员进程退出码透传。

## v2.1.0 — 2026-11-04

### 新增

- `persona` 子命令：查看当前人格，或者 `persona set "..."`、`persona set --file ...`、`persona reset`。
- 面板加了一个人格输入框，带「保存」「保存并应用」「恢复内置默认」。
- 改 JS 之后用 `node --check` 验语法，不通过就不写盘；没装 node 时只查括号配平。
- Scoop 清单 `docs/scoop/wbpojia.json`，以及 `docs/scoop.md`、`docs/compatibility.md`。

### 变更

- 命令从 11 个变 12 个，加了 `persona`。
- 闸门从 2 个加到 5 个。除了原来那两个，补上 `BashTool.needsApproval`（真正弹审批的那个）、`isSandboxForcedByManagedPolicy`、`getDestructiveCommandWarning`。
- `status` 的 L3 段逐条列出闸门名和状态。
- `apply --quiet` 先比指纹，没变就直接退出，不再全量扫描。
- Release 包名改成 `wbpojia-v2.1.0-win64.zip`。

### 修正

- 改了人格，已经打过补丁的文件不更新。原因是为省一次 386 KB 写盘而跳过「哈希对不上」的文件，把人格变更一起吞了。现在哈希对不上就重写。
- `persona reset` 会把 "reset" 当成正文写进去。

## v2.0.0 — 2026-11-02

第一次单独发版。

- 引擎重写：六层分开输出，加了 `doctor`，控制台代码页自己接管（修 v1.1 的乱码）。
- 打出两个 exe：控制台版和无窗口的面板版，双击都是开面板。
- L2 补上漏扫的 `node_modules\@genie\agent-harness\cli\product.json`。
- L5 删的是已不存在的文件名，改成按 `<pid>-<uuid>` 命名逐份判断。
- `--ask-mode` 之前空转，因为唯一靶点没有 `<content_policy>`，改动被跳过逻辑丢了。
- `revert` 会拿旧 `.pojia.bak` 覆盖客户端后来写的新记忆。
- `apply --full` 先中和文件保护再整块替换政策块，中和白做。
- `guard-install --dry-run` 一直返回 1；两条计划任务都补了 `/RL HIGHEST`。

## v1.1（归档）

仓库化之前的脚本版本，留在 `pojia-wb.py.v1.1-archive`。

## v1.0（早期）

从 pojia-next 拆出 WorkBuddy 这一路。细节没有留存，只剩 `pojia-wb.py.bak-20261025`。
