# dsh022-conformance-ci-2 — conformance②：CI 门禁 + 0.2.0 回归 + PR（kanban-dev-1）

日期：2026-12-12 · 分支 `task/dsh022-conformance-ci-2-gitea-conformance-gate` · 卡片 `dsh022-conformance-ci-2` · module=conformance · repo=dev/dsh-api-facade

## 理解

上一卡 `dsh022-conformance-ci-1` 已把三走廊 profile-lock 与 `.github/workflows/ci.yml` 的
docker matrix 落地，但 `.gitea/workflows/ci.yml`（Gitea 上真正门禁 PR 的 CI，`runs-on: dev`）
仍是纯 `npm test` 门禁、无 conformance。本卡要把它补上：CI 中对 `0.2.1-rc.5` 与 `0.2.2-rc.5`
各跑一次 **pinned** conformance，并把 `0.2.0` 回归也纳入；若 `dev` runner 不能跑 docker，
则给可复制本地命令并在文档写明限制、**不得静默跳过**。

## 做法

- **`.gitea/workflows/ci.yml` 新增 `conformance` job**：`matrix.dsh = ["0.2.0-rc.2","0.2.1-rc.5","0.2.2-rc.5"]`
  （0.2.0 = 默认走廊回归行；0.2.1/0.2.2 = 本卡要求各跑一次的两个 pinned 走廊）。每行：
  `gen-env.sh`（写 `DSH_VERSION`）→ `docker compose build`（`docker/Dockerfile` 按
  `docker/profile-lock/<version>.package-lock.json` 走 `npm ci` 可复现安装，即“pinned”）→
  `up -d --wait --timeout 420` → `node docker/smoke.mjs` → `node conformance/conformance.mjs` → `down -v`。
- **runner 无 docker 的响亮跳过（不静默）**：job 先探测 `docker info` + `docker compose version`；
  无 docker 时打 `::warning` 注解 + 大字横幅 + 可复制本地命令，然后 `exit 0`（保持 PR 可合并）；
  `conformance/README.md` 新增 “Gitea CI — the PR gate” 小节，写明限制与本地命令。
- 未改运行时代码；只改 `.gitea/workflows/ci.yml` 与 `conformance/README.md`。

## 自证

- `npm test` → **89 pass / 0 fail**（无回归）。
- CI 全绿：`ci / test`（push + pull_request）+ `ci / conformance` ×3 corridor（push + pull_request）
  均 success。conformance 行完成时间 **21–26s** = 走了响亮跳过分支（真实 docker build 需数分钟，
  25s 不可能跑完 compose 构建+起栈+smoke+conformance），由此**实锤 `dev` runner 无 docker**。
- `conformance/README.md` 已写明限制 + 本地命令；PR body 已贴配置 diff 与运行命令。

## 踩坑

1. **`dev` runner 无 docker**：conformance 行 25s 完成，只能是无 docker 的跳过分支。本 agent
   容器同样 `docker: command not found`，所以无法在本地真跑 pinned conformance——与 ci-1 笔记
   “本容器无 docker”一致。真实矩阵只跑在 GitHub Actions 侧（`.github/workflows/ci.yml`，本仓库是
   GitHub 镜像，非 Gitea 门禁）。
2. **Gitea actions 日志 API 不可用**：`/api/v1/repos/.../actions/runs|tasks` 全部 404（Gitea 1.22），
   读不到 job 日志/注解；docker 缺席的结论靠“完成时长 25s”推出（设计上无 docker 必走跳过分支，
   该分支无条件打印 warning + 横幅，所以不会静默）。
3. **git 网络**：沿用 ci-1 笔记——fetch 加 `-c http.sslVerify=false`（自签证书）；push 用
   `https://<gitea-token>@gitea.ohdsh.com/...` 显式带 token，用完 `unset`。token 绝不打印。
4. **建 PR**：Gitea 1.22 的 `POST /pulls` 实际返回 `draft: true`（`WIP:` 标题前缀也一并带上，
   双保险）。`mergeable` 刚建时为 `false`，等 CI 跑完再读才准。

## 结果

- 提交 `c11119b`，PR #5（WIP 草稿）：https://gitea.ohdsh.com/dev/dsh-api-facade/pulls/5
- 卡已 `task.move` → testing、`task.link_ext` 挂 PR。

## 范围外 / 留给后续

- `dev` runner 补 Docker daemon（+ compose 插件）后，本 job 会自动从“响亮跳过”转为真实跑门禁，
  无需改 workflow。
- `0.1.5-rc.2` 走廊锁仍记录 facade 0.2.5（既有债，本卡未动）。
