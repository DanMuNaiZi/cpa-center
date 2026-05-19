# CPA Control Center 项目维护指南

本文档用于把当前项目迁移到新的仓库后继续维护，也可以作为新仓库的中文 `README.md` 基础版本。

## 项目定位

CPA Control Center 是一个面向 CPA 管理接口的桌面运维工具，用来维护 Codex auth 账号池。

它把账号池的连接配置、inventory 同步、账号扫描、额度检查、维护操作、任务日志、扫描历史和问题账号导出集中在一个桌面应用里，适合不想长期依赖浏览器页面、localhost 面板或终端脚本管理账号池的场景。

当前项目主要面向 `router-for-me/CLIProxyAPI` 暴露的 CPA 管理接口。

## 技术栈

- 桌面框架：Wails v2
- 后端：Go
- 前端：Vue 3 + TypeScript + Vite
- UI：Element Plus
- 状态管理：Pinia
- 图表：ECharts
- 本地存储：SQLite，使用 `modernc.org/sqlite`
- 测试：Go test + Vitest

## 目录结构

```text
.
|-- main.go                         # Wails 应用入口
|-- app.go                          # 暴露给前端调用的 Go 绑定方法
|-- wails.json                      # Wails 项目配置
|-- internal/backend/               # 核心业务逻辑
|   |-- backend.go                  # 后端服务初始化、设置、任务入口
|   |-- client.go                   # CPA 管理接口客户端
|   |-- store.go                    # SQLite 和本地设置存储
|   |-- operations.go               # 扫描、维护、账号操作
|   |-- quotas.go                   # Codex quota 快照逻辑
|   `-- scheduler.go                # 应用内定时任务
|-- frontend/
|   |-- package.json                # 前端依赖和脚本
|   `-- src/                        # Vue 前端源码
|-- build/                          # Wails 构建资源
`-- .github/workflows/              # GitHub Actions 构建发布流程
```

## 本地环境要求

推荐环境：

- Go：`1.24` 或更高版本
- Node.js：`22 LTS`
- npm：随 Node 22 安装即可
- Wails CLI：`v2.11.0`
- Windows：需要 WebView2 Runtime

安装 Wails CLI：

```powershell
go install github.com/wailsapp/wails/v2/cmd/wails@v2.11.0
```

检查环境：

```powershell
wails doctor
```

## 首次拉取后初始化

```powershell
cd F:\code\test\cpa-control-center
go mod download
cd frontend
npm ci
cd ..
```

如果只是开发运行，也可以直接执行 `wails dev`，Wails 会根据 `wails.json` 自动执行前端安装和开发服务。

## 本地开发运行

```powershell
cd F:\code\test\cpa-control-center
wails dev
```

开发模式会启动：

- Wails dev server
- Vite 前端 dev server
- 桌面开发版应用进程

如果只想看前端页面，可以进入前端目录：

```powershell
cd frontend
npm run dev
```

注意：只运行 Vite 时，Wails 绑定的 Go 方法不会完整可用，真正联调仍应使用 `wails dev`。

## 测试和构建

后端测试：

```powershell
go test ./...
```

前端测试：

```powershell
cd frontend
npm test
```

前端类型检查和生产构建：

```powershell
cd frontend
npm run build
```

桌面应用构建：

```powershell
wails build -clean -platform windows/amd64
```

构建产物默认输出到：

```text
build/bin/
```

## 日常维护流程

建议每次改动按这个顺序做：

1. 先看当前工作区状态：

```powershell
git status --short --branch
```

2. 后端改动后至少运行：

```powershell
go test ./...
```

3. 前端改动后至少运行：

```powershell
cd frontend
npm test
npm run build
```

4. 发布或交付前运行：

```powershell
wails doctor
wails build -clean -platform windows/amd64
```

5. 变更涉及 CPA 接口、账号状态、维护动作、quota 解析时，需要补充或更新 `internal/backend` 下对应测试。

## 本地数据位置

应用数据目录由 Go 的 `os.UserConfigDir()` 决定，Windows 下通常是：

```text
C:\Users\<用户名>\AppData\Roaming\CPA Control Center
```

这里保存本地设置、SQLite 状态、日志和导出文件。迁移机器或排查线上问题前，建议先备份这个目录。

敏感信息包括：

- CPA `Base URL`
- `Management Token`
- 本地账号池快照
- 导出的异常账号列表

这些内容不要提交到 Git 仓库。

## 关键功能边界

当前应用做的事情：

- 保存 CPA 管理接口连接配置
- 同步 CPA auth inventory 到本地
- 按 provider、target type、plan 等条件查看账号
- 执行全量或增量扫描
- 识别 `Pending`、`Normal`、`401 Invalid`、`Quota Limited`、`Recovered`、`Error`
- 执行维护动作：删除 401、禁用或删除额度用尽账号、恢复可用账号
- 查看 Codex quota 快照
- 导出 401 和额度用尽账号
- 在应用打开期间按 cron 执行扫描或维护

当前应用不重点覆盖：

- 在 GUI 内创建或导入 auth 文件
- 在桌面端内部跑 OAuth 登录流程
- 替代 CPA 的完整管理后台
- 应用关闭后继续执行系统级定时任务

## 迁移到新仓库

如果要把当前代码推到新的 Git 仓库，推荐流程如下。

先确认当前状态：

```powershell
git status --short --branch
git remote -v
```

如果新仓库已经在 GitHub、GitLab 或 Gitea 创建为空仓库，可以把旧远程保留为 `upstream`，把新仓库设为 `origin`：

```powershell
git remote rename origin upstream
git remote add origin <你的新仓库地址>
git push -u origin master
git push origin --tags
```

如果新仓库默认分支希望叫 `main`：

```powershell
git branch -M main
git remote rename origin upstream
git remote add origin <你的新仓库地址>
git push -u origin main
git push origin --tags
```

如果不需要保留旧远程名称，也可以直接替换：

```powershell
git remote set-url origin <你的新仓库地址>
git push -u origin master
git push origin --tags
```

推送前建议先提交当前维护文档：

```powershell
git add PROJECT_MAINTENANCE.zh-CN.md
git commit -m "docs: add Chinese maintenance guide"
```

注意：当前工作区如果还有你自己的未提交文件，例如 `.claude/` 或已有 `go.mod` 状态，需要先确认是否要一起提交。

## 新仓库建议设置

建议新仓库开启：

- 默认分支保护
- Pull Request 合并流程
- CI 必须通过后才能合并
- Tag 发布流程，例如 `v0.1.0`
- 禁止提交 token、账号池导出、SQLite 数据库等敏感文件

建议保留现有 GitHub Actions：

```text
.github/workflows/build-and-release.yml
```

它已经包含 Windows 和 macOS 构建流程，推送 `v*` tag 时会生成 release。

## 发布流程

常规发布可以这样做：

```powershell
go test ./...
cd frontend
npm test
npm run build
cd ..
wails build -clean -platform windows/amd64
```

确认无误后打 tag：

```powershell
git tag v0.1.0
git push origin v0.1.0
```

GitHub Actions 会按 `.github/workflows/build-and-release.yml` 构建发布产物。

## 维护重点

后端重点关注：

- `internal/backend/client.go`：CPA 接口路径、请求头、错误处理和重试逻辑
- `internal/backend/store.go`：SQLite schema、迁移和本地数据兼容
- `internal/backend/operations.go`：扫描、维护、批量账号操作
- `internal/backend/quotas.go`：Codex quota 响应解析和快照覆盖范围
- `internal/backend/scheduler.go`：应用内 cron 调度和任务互斥

前端重点关注：

- `frontend/src/views/`：页面级交互
- `frontend/src/stores/`：前端状态和后端调用
- `frontend/src/components/`：可复用组件
- `frontend/src/i18n/messages.ts`：中英文文案
- `frontend/src/types.ts`：前后端数据结构映射

改动原则：

- CPA 接口字段变化时，先更新后端解析和测试，再更新前端展示
- 涉及删除、禁用、恢复等破坏性动作时，必须保留确认流程
- 涉及扫描和维护任务时，保持同一时间只允许一个任务运行
- 涉及本地存储时，只做向前兼容迁移，不破坏已有用户数据
- 涉及敏感信息时，不写入日志、不提交到仓库

## 常见问题

### `wails dev` 启动慢

第一次启动会下载 Go 依赖、安装前端依赖并编译桌面端，时间会比较长。后续启动会快很多。

### 浏览器能打开 Vite，但桌面端不可用

只运行 `npm run dev` 不会启动 Wails Go 绑定。需要使用：

```powershell
wails dev
```

### WebView2 相关错误

先运行：

```powershell
wails doctor
```

如果 WebView2 未安装，需要安装 Microsoft Edge WebView2 Runtime。

### 前端依赖不一致

优先使用锁文件安装：

```powershell
cd frontend
npm ci
```

### Git 显示 `go.mod` 修改但内容无变化

可能是行尾或文件状态刷新导致。提交前先确认：

```powershell
git diff -- go.mod
git diff --numstat -- go.mod
git status --short
```

不要在没确认的情况下重置别人的改动。

## 建议的提交规范

```text
feat: add quota auto refresh
fix: handle missing auth file fields
docs: add Chinese maintenance guide
test: cover scan state classification
chore: update Wails build config
```

## 推新仓库前最终检查清单

- `go test ./...` 通过
- `frontend` 下 `npm test` 通过
- `frontend` 下 `npm run build` 通过
- `wails doctor` 通过
- `.gitignore` 没有遗漏本地数据、日志、构建产物
- 没有提交 CPA token、账号导出、SQLite 数据库
- 新仓库 remote 地址正确
- 默认分支名称确认是 `master` 还是 `main`
- tag 发布策略确认
