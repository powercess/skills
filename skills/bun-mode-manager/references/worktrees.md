# 工作树并行开发

仅当用户明确要求在 git worktree 中开发、或要求并行开多棵树时启用。默认不为普通任务创建工作树；创建前先 `git worktree list`，路径或分支已存在时复用或报告，不重复创建。

worktree 管理不是独立工具，它并入同一条 `mode:*` 入口：`bun run mode:*` 在任意一棵树、仓库内任意子目录下都必须能工作。实现前先读 [控制台输出契约](console-output.md)，配置与运行状态的通用规则仍适用；实现或改动时逐条核对 [场景清单](worktree-scenarios.md)，每条给出触发条件、必须行为与禁止行为。

## 身份分层

```text
canonicalRoot = realpath(git rev-parse --show-toplevel)
gitCommonDir  = realpath(git rev-parse --path-format=absolute --git-common-dir)
repoKey       = sha256("mode:v1\0"    + canonicalRoot)
familyKey     = sha256("mode:wt:v1\0" + gitCommonDir)
```

- `repoKey` 保持现有算法，继续决定端口、日志、锁、证书目录、容器与卷命名空间：每棵树完全独立。
- `familyKey` 标识同一 clone 的全部 worktree。禁止用 remote URL 或目录名当家族身份：不同 clone 用 remote 会共享命名空间，同 clone 多树用路径又不会共享。
- 从任意子目录执行命令都要先解析到仓库根；禁止用 cwd 的 basename 或相对路径当身份。
- 主工作树取 `git worktree list --porcelain` 的第一个非 bare 条目，只用于展示与拒绝删除。命令不要求主树目录存在；主树被移动或删除时如实报告，不自动重建。

## 存放位置

- 默认把工作树放在仓库外的家族容器，例如 `<主树父目录>/<主树名>-worktrees/<slug>`，每棵树一个子目录；容器可由共享配置覆盖。
- 不默认放进主树工作目录：主树工作目录删除或移动会连带丢失这些 checkout。允许显式配置到主树已 gitignore 的 `.local/`，但 `add`/`config` 必须持续警告耦合风险；其它仓库内部路径默认拒绝。
- 存在性唯一真源仍是 `git worktree list`。工作树元数据在 `<gitCommonDir>/worktrees/`，从任一存活工作树都能 `list`/`add`/`remove`/`prune` 整个家族；主树目录不存在只影响该条目（标 `prunable`）。
- `gitCommonDir` 本身丢失或移动时全部工作树失效；报告家族不可达，不尝试猜测或重建旧路径。

## 状态归属

| 内容 | 位置 | 生命周期 |
| --- | --- | --- |
| 家族共享策略 | `<gitCommonDir>/mode/config.json`（0600） | 随 `.git` 存续，clone 不携带 |
| 家族元数据与墓碑 | `<gitCommonDir>/mode/worktrees.json` | 同上，锁与原子替换 |
| 树本地覆盖 | `<worktree>/.local/mode.json` | 随该树 |
| 树运行事实 | `<worktree>/.local/mode/runtime.json` | 随该树，删除树即消失 |
| 家族锁 | `<gitCommonDir>/mode/locks/family.lock` | 随 `.git` |
| 家族证书与私钥 | `<gitCommonDir>/mode/tls/`（私钥 0600） | 随 `.git`，只读挂载进容器 |

- 共享文件与注册表必须位于 `gitCommonDir` 下，不能放进任一 worktree 的 `.local/`：该目录可被手动删除，且共享策略不属于单个 checkout。
- 树内 `.local/mode/` 只放该树的运行事实，随树删除而消失，天然不产生跨树垃圾；不得把它当第二份配置来源，也不得在删除树后重建这份状态。
- 配置中禁止出现端口、URL、PID、`repoKey`、`familyKey`；出现即报错并指出该值由什么派生。

## 配置分层

优先级（后者覆盖前者）：内置默认 → 家族共享 → 树本地覆盖 → 环境变量 `MODE_*` → CLI 参数。派生值不参与覆盖链，由输入计算得出。

每个键在命令注册表里声明 `scope`：`shared` | `local` | `derived`。解析、校验、`--set`、help 与文档读同一张表。

| 键 | scope | 说明 |
| --- | --- | --- |
| `mode` | shared | 家族默认值；切换规则见下 |
| `services` | shared | 启用哪些服务；树可收窄，允许扩宽但 `list` 标记 |
| `bindHost` | shared | `0.0.0.0` / `127.0.0.1` |
| `tls.enabled`、`tls.trust` | shared | 家族共享一张自签证书，SAN 与端口无关，信任只做一次 |
| `portRange` | shared | 所有树从同一窗口取端口，冲突才能汇总 |
| `logs`、`storage` | shared | 字段与 [磁盘与缓存生命周期](storage-lifecycle.md) 一致 |
| `services` 收窄、`pinnedPorts` | local | 树级例外 |
| `repoKey`、`familyKey`、`actualPort`、`url`、`pid`、`instanceId`、`certPath`、`buildBaseline`、`lastUsed` | derived | 写入任一配置文件即硬报错 |

- 共享值修改对所有树的**下一次命令**生效；已运行实例必须 reload/restart 才生效，`status` 标“配置已变更，需 reload”，不得谎报已生效。
- `mode` 的共享值是默认。切换前检查其它树的 `runtime.mode`：存在不同模式的运行实例就拒绝并列出；`--force` 只改共享默认，不触碰其它树实例。`status`/`list` 显示“共享默认 X · 本树运行 Y”，不一致标 `≠`。
- 写共享文件用家族锁 + 原子替换，保留其它字段；写树本地用树锁。损坏或不支持版本时写命令报错，读命令降级为内置默认并告警，不静默重置。

## 端口与资源

- 基线按 `repoKey + mode + serviceName` 派生，沿用 design.md 的有界顺延（如 32 次），HTTP 与数据库等分别派生。
- 轮询候选前读取注册表与各树 `runtime.json` 中**已核验**的占用端口，优先避开；最终仍以 `bind()` / Docker publish 结果为准。禁止“探测空闲→关闭→启动”的竞态预留，禁止分布式端口分配器。
- 健康通过后持久化 `actualPort`、`instanceId` 并镜像进注册表 `lastSeen`。`list` 的停止树地址列写 `—`，`status` 显示“上次使用（已释放）”，都不得当作当前可用地址。
- 两棵树对同一服务声明同一 `actualPort` 且都声称运行，属于状态异常：报冲突，不择一信任。
- `pinnedPorts`（树本地，可选，供书签、OAuth 回调、外部 webhook）：写入前校验未被其它活树核验占用；启动不做顺延，失败即失败并给出占用者；`list` 标“固定”。
- 多树并行时 stateful 服务各自独立卷/容器（由 `repoKey` 派生），不共享数据库；共享依赖需显式配置并在面板中标出。

## 命令

`package.json` 只暴露一个入口，例如 `"mode:worktree": "node scripts/mode.mjs worktree"`，其余靠子命令，避免脚本表与 help 三处不同步。

| 子命令 | 行为 | 硬性约束 |
| --- | --- | --- |
| `add <名称>` | 基于**当前树 HEAD** 新建 worktree 与新分支，默认路径 `<主树父目录>/<主树名>-worktrees/<slug>` | `--from <ref>`、`--branch`、`--detach`、`--dir`；不复制 `node_modules`、`.env`、证书、运行状态；结束打印解析后的配置、分配端口与下一步命令 |
| `list` | 全家族概览 | 只读、不取其它树的锁；`--all` 含墓碑，`--health` 才做 HTTP 探测，`--json` 显式启用 |
| `status [名称]` | 单树详情：git 摘要 + 运行状态 + 配置来源 | 读他人 `runtime.json` 必须校验 `repoKey`、PID 创建时间、`instanceId`；未通过写“状态过期”，不访问旧端口 |
| `config` | 合并配置与来源标签 | `--show` 默认；`--explain <key>` 输出完整优先级链；`--diff` 列本树覆盖；`--set k=v --scope shared\|local`；`--json` |
| `remove <名称>` | 停止 → 删除 → 登记墓碑 | 见下节顺序 |
| `prune` | git 与注册表对账 | 分类 `missing-dir`、`unregistered`、`moved`、`tombstoned-but-alive`；默认只报告，`--git` 才执行 `git worktree prune`，`--rebuild` 仅在注册表损坏时重建现存条目 |
| `watch` | 可选：轮询收敛并逐行输出变更 | 不设默认守护进程，不依赖 inotify |

## 删除事务

顺序固定，任一步失败即中止且不改注册表：

1. 解析名称或路径，校验 `<target>/.git` 的 gitdir 指向本家族 `<gitCommonDir>/worktrees/<id>`；拒绝主树，拒绝**当前树**——git 在自己目录内执行 `git worktree remove .` 会返回 0 并直接删掉 cwd，必须自行拦截（含 cwd 位于目标树子目录的情况）。
2. 读目标 `runtime.json` 并核验身份；存在运行实例且未给 `--stop` 即拒绝。`--stop` 时以 `cwd=<target>` 调用目标树自己的 `mode:stop`（用目标树锁，结束并释放后再进家族锁；禁止同时持有家族锁与树锁）。
3. 脏树无 `--force` 拒绝；`--force` 先输出 `git -C <target> status --porcelain` 摘要，明确将丢失的未提交改动。
4. `git worktree remove <path>`。
5. 家族锁内写墓碑（`removedAt`、原因、最后已知 branch/commit/URL/端口），保留 7 天后由 `prune` 回收，`list --all` 期间可见。
6. 目标 `.local/mode/` 随目录消失，无需额外清理；不得反向重建。

## 变更感知

- 存在性唯一真源是 `git worktree list --porcelain`：外部 `git worktree add`、手动 `rm -rf`、`git worktree move` 都在下一次读取时收敛。不做双写事件，不靠文件监听。
- `prunable` 属性识别目录缺失；路径变化按 gitdir 匹配（`git worktree move` 后 gitdir 不变）；注册表有墓碑而 git 仍列出，视为复活：清除墓碑并提示。
- 墓碑只解释“为什么没了”，不是存在性来源。
- 并发 `add`/`remove`/`prune` 由家族锁串行；git 自身对 `.git/worktrees` 的锁冲突原样透传，不改写错误。

## 迁移

首次在旧项目运行时，把扁平 `.local/mode.json` 按 `scope` 拆分：共享键仅在家族文件缺该键时导入，本地键留在原文件，派生态键丢弃并告警。迁移不得改变任一 checkout 的现有有效行为：与已存在共享值不同的本地值落为本地覆盖并提示，不被共享值静默替换。旧文件保留为备份，新结构成为唯一读取来源；并发迁移由家族锁串行。

## 验收

1. 主树 + 2 棵链接树各自 `start`：端口与 URL 互异；从任一棵树执行 `list` 结果一致，仅 `*` 不同。
2. `add` 默认基于当前 HEAD 建新分支；分支被占用时透传 git 报错与占用路径。
3. 在目标树内 `remove .`、`remove` 主树均被拒绝；脏树无 `--force` 拒绝，`--force` 先打印丢失清单。
4. 运行中无 `--stop` 拒绝；`--stop` 后其它树 `list --all` 见墓碑，默认列表不再出现。
5. 手动 `rm -rf` 目标树后，其它树标“目录缺失（可 prune）”不崩溃；`prune --git` 收敛。
6. 双 shell 并发 `add`/`remove`：串行、无重复条目、无半写 JSON。
7. 截断 `worktrees.json`：`list` 降级告警，`add`/`remove` 拒绝并提示 `--rebuild`。
8. 改共享 `bindHost`/HTTPS：所有树下次 `start` 生效，已运行树 `status` 标“需 reload”。
9. 配置文件写入 `ports`/`repoKey`/`familyKey`：硬报错。
10. 树 A 切模式而树 B 运行不同模式：拒绝并列出；`--force` 后 B 实例未被触碰且显示 `≠`。
11. `list`/`config` 满足 TTY 彩色、`NO_COLOR` 保留排版、`--json` 可直接 `JSON.parse`。
