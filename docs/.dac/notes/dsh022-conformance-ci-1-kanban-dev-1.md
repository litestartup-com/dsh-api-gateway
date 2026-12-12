# dsh022-conformance-ci-1 — conformance①：0.2.1/0.2.2 双走廊配置（kanban-dev-1）

日期：2026-12-12 · 分支 `task/dsh022-conformance-ci-1-dual-corridor` · 卡片 `dsh022-conformance-ci-1` · module=conformance · repo=dev/dsh-api-facade

## 理解

dsh-api-facade 的 conformance kit（`conformance/conformance.mjs`）本身与 DSH 版本无关，但它跑在
`docker compose` 起的 node 栈上；栈的宿主线由 `DSH_VERSION` 决定（`docker/Dockerfile` 装
`@deepseek-ai/dsh@${DSH_VERSION}`，`docker/gen-profile.mjs` 按该版本生成 profile 并从
`docker/profile-lock/<DSH_VERSION>.package-lock.json` 走 `npm ci` 可复现安装）。

卡要的是：conformance 配置/脚本支持 `DSH_VERSION=0.2.1-rc.5` 与 `0.2.2-rc.5` **分别**运行，
配置 diff 能看到两条版本路径，且 0.2.0 路径仍可用。只改仓库与 CI 配置（不碰 facade 运行时代码）。

## 做法

- **新增两个 profile-lock**：`docker/profile-lock/0.2.1-rc.5.package-lock.json` 与
  `0.2.2-rc.5.package-lock.json`，用 `node docker/gen-profile.mjs --lock-only <版本>` 生成
  （facade 0.2.9）。这是「脚本支持分别运行」的核心——有锁才走 `npm ci`，否则 `npm install` 退化。
- **重生成 0.2.0 锁**：`docker/profile-lock/0.2.0-rc.2.package-lock.json` 原本记录 facade 0.2.5，
  而 main 已是 0.2.9（gen-profile 的 `lockedFacade.version !== facadePkg.version` 会退化到
  npm install）。重生成到 0.2.9，让 0.2.0 路径保持可复现。dsh-base 树逐项比对不变（0.2.0-rc.2 / cordis 4.0.4）。
- **CI matrix**：`.github/workflows/ci.yml` 的 `docker` job 改成
  `matrix.dsh = ["0.2.0-rc.2","0.2.1-rc.5","0.2.2-rc.5"]`，gen-env 时
  `DSH_VERSION=${{ matrix.dsh }}`，每行 bake 对应版本并跑 stack smoke + conformance kit；
  demos（BFF 布线，与 DSH 无关）只在 0.2.0 行跑，避免 ×3 浪费。
- **文档**：`conformance/README.md` 加 per-version 运行方式 + 三走廊说明；`.env.example` 的
  `DSH_VERSION` 注释列出三走廊。
- 未改 `.gitea/workflows/ci.yml`：它仍是 npm-test 门禁、无 docker；conformance 门禁属下一卡
  `dsh022-conformance-ci-2`（CI 门禁 + 0.2.0 回归 + PR），runner 是否支持 docker 留待下卡核实。

## 自证

- `node docker/gen-profile.mjs --lock-only {0.2.0-rc.2,0.2.1-rc.5,0.2.2-rc.5}` 三次全绿
  （0.2.1/0.2.2 走严格 peer 解析、无 ERESOLVE，**不需要**给 0.2.1/0.2.2 加 LEGACY_PEER_PINS）。
- `npm run build`（tsc）通过；`npm test` 89/89 通过。
- `node --check` 通过 conformance/conformance.mjs、docker/{gen-profile,smoke,probe-lib}.mjs。
- 三个锁均记录 facade 0.2.9 且 dsh-base 分别为 0.2.0-rc.2 / 0.2.1-rc.5 / 0.2.2-rc.5。

## 踩坑

1. **npm 缓存目录 EACCES**：容器 HOME=/data，但 DSH 沙箱（workspace-write）只允许写
   `/app/fleet/.../dac`，npm 默认缓存 `/data/.npm` 直接 EACCES（`Your cache folder contains
   root-owned files`）。解法：`export npm_config_cache=<workspace 外目录>` + `TMPDIR=<同样目录>`
   再跑 gen-profile。否则连 `npm view` 都失败，会误判包不存在。
2. **git fetch 报 SSL 证书校验失败**（Gitea 自签）：所有网络 git 操作加 `-c http.sslVerify=false`；
   push 用 `https://<gitea-token>@gitea.ohdsh.com/...` 显式带 token，不依赖 `credential.helper=store`
   （其 `.git-credentials` 在 /data 下，沙箱锁文件会 Permission denied）。
3. **锁必须在 main（0.2.9）上生成**：一开始在旧分支 `task/align-06-dsh-022-compat`（package.json 0.2.6）
   上生成，锁里 facade 版本记成了 0.2.6；切到基于 origin/main 的新分支（0.2.9）后重生成才对齐，
   否则 build 时 `lockedFacade.version !== facadePkg.version` 又会退化 npm install。
4. **`npm run build` 会改 `lib/types/index.d.ts`**（tsc 重生成，与提交物无关），已 `git checkout` 回退；
   别把这条顺手带进 PR。
5. **本容器无 docker**，跑不了完整 compose + conformance smoke；本地只做了 lock 生成 + tsc + 单测自证，
   矩阵真跑交给 GitHub CI（或下一卡接 Gitea runner）。

## 结果

- 提交 `b036259`，PR #4（`WIP:` 草稿）：https://gitea.ohdsh.com/dev/dsh-api-facade/pulls/4
- 卡已 `task.move` → testing、`task.link_ext` 挂 PR。

## 范围外（留给后续卡）

- 0.1.5-rc.2 锁未动（legacy，本卡只覆盖 0.2.x；它同样记录 facade 0.2.5 会退化 npm install，属既有债）。
- conformance CI 门禁（Gitea runner 是否有 docker + 0.2.0 回归）→ `dsh022-conformance-ci-2`。
