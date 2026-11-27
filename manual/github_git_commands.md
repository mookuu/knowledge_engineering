# Git / GitHub 操作备忘

> **适用**：本地 Git 仓库与 GitHub 远端（HTTPS / SSH）。  
> **平台**：Windows PowerShell / Git Bash；命令在 macOS / Linux 上通常相同。  
> **来源**：整理自 `Java/src/main/resources/document/tool/Github.md`（含配图）。  
> **官方**：[Git 文档](https://git-scm.com/doc) · [GitHub CLI](https://cli.github.com/manual/)

---

## 一、三个区域（先建立直觉）

| 区域 | 英文名 | 作用 |
|------|--------|------|
| **版本库** | History（Repository） | 已 `commit` 的快照链，在 `.git` 目录 |
| **暂存区** | Stage（Index） | `git add` 之后、等待提交的内容 |
| **工作目录** | Working Directory | 磁盘上正在编辑的文件 |

![Git 三区：History、Stage、Working Directory](images/git-three-areas.png)

*上图：数据可在三层之间上下流动——`add` 进暂存区，`commit` 进版本库；`checkout` / `reset` / `restore` 可从上层回到下层。*

---

## 二、最先记住的 10 个命令

| 命令 | 作用 | 记忆提示 |
|------|------|----------|
| `git status` | 查看修改、暂存、未跟踪文件 | 动手前先 status |
| `git add <file>` | 把文件放入暂存区 | add = 上车 |
| `git add .` | 暂存当前目录全部变更 | 慎用，先看清 diff |
| `git commit -m "说明"` | 提交暂存区生成快照 | 说明写「为什么」 |
| `git pull` | 拉取远端并合并到当前分支 | 推送前先 pull |
| `git push` | 推送到远端 | 首次用 `-u origin HEAD` |
| `git diff` | 工作区 vs 暂存区差异 | 未 add 的改动 |
| `git diff --staged` | 暂存区 vs 上次提交 | 将要 commit 的内容 |
| `git log --oneline -10` | 最近 10 条提交 | 查历史 |
| `git clone <url>` | 克隆远程仓库 | 只需做一次 |

---

## 三、基本命令（对照三区）

| 命令 | 作用 |
|------|------|
| `git add <files>` | 把当前改动放入**暂存区** |
| `git commit` | 给暂存区做快照并写入**版本库** |
| `git reset -- <files>` | 撤销最后一次 `git add`（文件仍在工作区） |
| `git reset` | 撤销**全部**暂存 |
| `git checkout -- <files>` | 用暂存区覆盖工作区，**丢弃本地修改**（危险） |
| `git restore <files>` | Git 2.23+，同上，语义更清晰 |

### 交互模式（按块挑选）

对 diff 的每个 **hunk** 单独决定保留或丢弃：

| 命令 | 作用 |
|------|------|
| `git add -p` | 交互式暂存 |
| `git reset -p` | 交互式取消暂存 |
| `git checkout -p` | 交互式丢弃工作区修改 |

![交互式命令与三区数据流](images/git-interactive-mode.png)

---

## 四、日常提交流程

```powershell
cd D:\path\to\your-repo
git status
git add path/to/file.md          # 或 git add .
git commit -m "docs: 更新说明"
git pull                         # 有远端时先拉
git push                         # 或 git push -u origin HEAD
```

| 步骤 | 命令 | 说明 |
|------|------|------|
| 看状态 | `git status -sb` | `-sb` 显示简短分支信息 |
| 暂存 | `git add <paths>` | 只 add 需要的文件 |
| 提交 | `git commit -m "..."` | 一条完整句子作说明 |
| 同步下行 | `git pull` | 冲突时在该仓库内单独解决 |
| 同步上行 | `git push` | 失败见下文「推送重试」 |

---

## 五、跳过暂存区（已跟踪文件）

| 命令 | 作用 |
|------|------|
| `git commit -a -m "..."` | ① 所有**已跟踪**文件加入暂存并提交 ② 一步完成（不含新文件） |
| `git commit <files> -m "..."` | ① 指定文件暂存并提交 ② 等价于对这些文件 `add` + `commit` |
| `git checkout HEAD -- <files>` | ① 用**最后一次提交**覆盖工作区 ② 丢弃本地修改（危险） |

新文件必须先 `git add`，`-a` 不会自动包含未跟踪文件。

---

## 六、查看差异（Diff）

| 命令 | 比较对象 |
|------|----------|
| `git diff` | 工作区 ↔ 暂存区 |
| `git diff --staged` | 暂存区 ↔ 最后一次提交 |
| `git diff <commit1> <commit2>` | 两次提交之间 |
| `git log -p -2` | 最近 2 次提交及补丁 |

![Diff、checkout 与各层之间的流向](images/git-diff-flow.png)

*上图：从某次提交（如 `ed489`）可把内容检出到暂存区或工作区；`diff` 用于比较各层之间的差异。*

---

## 七、分支、HEAD 与提交链

![提交链、分支指针、HEAD 与 Stage / Working Directory](images/git-branches-head.png)

### 图中符号约定

| 元素 | 含义 |
|------|------|
| **绿色方框**（如 `a47c3` … `ed489`） | 提交 ID，指向父提交，组成历史链 |
| **橙色方框**（如 `stable`、`main`） | **分支**，是指向某次提交的指针 |
| **灰色 `HEAD`** | 当前检出的位置，通常叠在当前分支上 |
| **当前最新提交** | 例图中 `main` 指向 `ed489`，即该分支尖端 |
| **蓝色 Stage / 红色 Working Directory** | 与第一节相同，表示当前检出下的暂存与工作区 |

| 操作 | 命令 |
|------|------|
| 查看分支 | `git branch` / `git branch -a` |
| 新建并切换 | `git switch -c feature/xxx` |
| 切换分支 | `git switch main` |
| 合并进当前分支 | `git merge other-branch` |
| 查看拓扑 | `git log --oneline --graph -15` |

---

## 八、案例：从 Git 中移除 `.idea`（仍保留本地）

IDE 配置不应进仓库时：

```bash
echo .idea >> .gitignore
git rm --cached -r .idea
git add .gitignore
git commit -m "chore: ignore .idea and stop tracking"
git push origin main
```

| 步骤 | 说明 |
|------|------|
| `.gitignore` | 以后不再跟踪 `.idea` |
| `git rm --cached` | 只从索引删除，**不删本地文件夹** |
| `push` | 远端历史里仍可能有旧记录；敏感内容需另做历史清理 |

---

## 九、克隆与远端

| 命令 | 作用 |
|------|------|
| `git clone https://github.com/user/repo.git` | HTTPS 克隆 |
| `git clone git@github.com:user/repo.git` | SSH 克隆 |
| `git remote -v` | 查看远端地址 |
| `git fetch` | 只拉取不合并 |
| `git pull` | `fetch` + 合并到当前分支 |
| `git push -u origin HEAD` | 推送并设置上游分支 |

私有仓库：HTTPS 用 [Personal Access Token](https://github.com/settings/tokens)；SSH 配 `~/.ssh` 密钥。

---

## 十、GitHub CLI（`gh`，可选）

安装：[cli.github.com](https://cli.github.com/)。登录：`gh auth login`。

| 命令 | 作用 |
|------|------|
| `gh repo clone user/repo` | 克隆仓库 |
| `gh pr list` | 列出 PR |
| `gh pr create` | 创建 PR |
| `gh pr view <n> --web` | 浏览器打开 PR |
| `gh pr checkout <n>` | 检出 PR 分支 |
| `gh issue list` | 列出 Issue |
| `gh workflow run <name>` | 触发 Actions（需权限） |

日常 `add / commit / push` 用 **git** 即可；PR、Issue、Actions 用 **gh** 更方便。

---

## 十一、本机多仓库工作区（Windows）

工作区 `C:\Workspace\10.it\m1.code-workspace` 含多个**独立 Git 根**（各自 `git pull` / `push`）：

| 本地路径 | 远端仓库 |
|----------|----------|
| `C:\Workspace\10.it\10.basic\Java` | JavaBasic |
| `C:\Workspace\10.it\10.basic\Python` | PythonBasic |
| `C:\Workspace\10.it\20.system\AI` | AI |
| `C:\Workspace\10.it\30.knowledge\knowledge_engineering` | knowledge_engineering |
| `C:\Workspace\10.it\40.product\mind-sync` | mind-sync（按需单独操作） |

| 你说 | 通常操作 |
|------|----------|
| **拉取工作区** | 各仓库根目录分别 `git pull` |
| **提交推送** | 有改动的仓库分别 `status` → `add` → `commit` → `push` |

确认当前仓库根目录：

```powershell
git rev-parse --show-toplevel
```

---

## 十二、推送失败重试

网络不稳时，最多重试 6 次（首次 + 5 次），每次间隔 2～5 秒：

```bash
git push -u origin HEAD
# 仍失败可加大缓冲：
git -c http.postBuffer=524288000 push -u origin HEAD
```

失败后执行 `git status -sb` 确认本地是否已提交、是否领先远端。

**先判方向再动手**——两条路都可能挂，直连不是"必然不行"、代理也不是"万能绕行"。
2026-11-27 实测就出现过「直连正常、走代理反而失败」：按 12.1 挂上代理后报 `SSL_ERROR_SYSCALL`。
按报错对号入座：

| 报错 | 含义 | 动作 |
| --- | --- | --- |
| `Failed to connect to github.com:443 after 21085 ms: Could not connect to server` | 直连链路超时/被挡 | 本次命令临时挂代理，见 12.1 |
| `OpenSSL SSL_connect: SSL_ERROR_SYSCALL in connection to github.com:443` | 走代理时 TLS 握手被断（端口在监听、curl 也通，但 git 过不去） | **去掉代理走直连**，见 12.2 |
| `schannel: AcquireCredentialsHandle failed: SEC_E_NO_CREDENTIALS` | curl 自身的 TLS 凭证句柄问题 | 与网络无关，改用 `git ls-remote` 探活 |

### 12.1 直连超时：`Failed to connect to github.com:443`

本机直连 GitHub 常不通，约 21 秒后报：

```
fatal: unable to access 'https://github.com/mookuu/PythonBasic.git/':
Failed to connect to github.com:443 after 21085 ms: Could not connect to server
```

先分别验证「直连」与「本机代理」（本机代理端口是 **7897**，7890 不通）：

```bash
timeout 20 curl -sS -o /dev/null -w 'direct:%{http_code} %{time_total}s\n' https://github.com
timeout 20 curl -sS -x http://127.0.0.1:7897 -o /dev/null -w 'proxy:%{http_code}\n' https://github.com
```

> 注意：`curl` 在部分 Windows 环境会先报
> `schannel: AcquireCredentialsHandle failed: SEC_E_NO_CREDENTIALS`，
> 这是 curl 的 TLS 凭证句柄问题，不代表网络不通。此时看
> `netstat -an | grep 7897` 是否有 `127.0.0.1:7897 LISTENING`，
> 或用 `git ls-remote <url> HEAD` 直接探测。

直连 `000`、代理 `200` → 推送时临时挂代理（只对本次命令生效）：

```bash
git -c http.proxy=http://127.0.0.1:7897 push origin <branch>
```

若接着报 `could not read Username for 'https://github.com'` 或
`git: 'credential-manager' is not a git command`，说明没拿到凭证。分两步查：

1. 找不到 GCM：把 Git Credential Manager 目录加进 PATH。
2. PATH 有了还报下面两行，说明**从没配过 `credential.helper`**
   （`git config --get-all credential.helper` 为空），git 只能退回交互提示：

   ```
   error: failed to execute prompt script (exit code 66)
   fatal: could not read Username for 'https://github.com': No such file or directory
   ```

   2026-11-22 实测：补 `-c credential.helper=manager` **仍然失败**——git 内部调用
   `git credential-manager get` 时取不到值，而手动
   `printf 'protocol=https\nhost=github.com\n\n' | git-credential-manager get` 能正常返回。
   原因未查清，别在这上面耗时间。

**可靠做法**：从 Windows 凭证管理器取出已存凭证，一次性内嵌进推送 URL。
`-c credential.helper=` 必须清空，否则 git 还会去走坏掉的 helper。

```bash
export PATH="/c/Program Files/Git/mingw64/bin:$PATH"
TOKEN=$(printf 'protocol=https\nhost=github.com\n\n' | git-credential-manager get | sed -n 's/^password=//p')
git -c http.proxy=http://127.0.0.1:7897 -c credential.helper= \
  push "https://mookuu:${TOKEN}@github.com/mookuu/<repo>.git" <branch>
```

**用 URL 直推不会更新本地的 `origin/<branch>`**，所以 `git status -sb` 仍会假显示 `[ahead 1]`。
推送成功后补一次引用，并用 `ls-remote` 核对远端：

```bash
git update-ref refs/remotes/origin/<branch> <sha>
git -c http.proxy=http://127.0.0.1:7897 ls-remote \
  "https://mookuu:${TOKEN}@github.com/mookuu/<repo>.git" refs/heads/<branch>
```

成功时推送输出形如 `4252837..f7f1d68  master -> master`，`ls-remote` 返回的 sha 与本地 HEAD 一致。

> 不建议 `git config --global http.proxy ...`：代理一关，所有仓库的 git 操作都会失败。
> 需要长期生效时再临时加上，用完 `git config --global --unset http.proxy` 撤掉。

### 12.2 反向情况：代理挂、直连通（`SSL_ERROR_SYSCALL`）

2026-11-27 推送 PythonBasic 时实测：按 12.1 挂上 `-c http.proxy=http://127.0.0.1:7897` 反而失败。

```
fatal: unable to access 'https://github.com/mookuu/PythonBasic.git/':
OpenSSL SSL_connect: SSL_ERROR_SYSCALL in connection to github.com:443
```

此时容易误判成"网络彻底不通"，但实测证据都指向代理本身：

- `netstat -an | grep 7897` 有 `127.0.0.1:7897 LISTENING`，代理进程在跑；
- `curl -x http://127.0.0.1:7897 https://github.com` 返回 `200`；
- 同一时刻**去掉代理**、直连 `git ls-remote` / `git push` 全部正常。

即：git 的 TLS 握手经该代理时被断（端口能连、CONNECT 过不去或代理不处理 git 的 TLS），
与链路无关。处理方法就是**去掉 `-c http.proxy=...`**，其余照旧（凭证仍需按 12.1 的
"内嵌 TOKEN"办法处理）。

稳妥做法是两条路各探一次，谁通报用谁（都加 `timeout`，别让 git 默认卡 20 秒+）：

```bash
timeout 30 git ls-remote https://github.com/<owner>/<repo>.git refs/heads/master
timeout 30 git -c http.proxy=http://127.0.0.1:7897 ls-remote https://github.com/<owner>/<repo>.git refs/heads/master
```

> 结论：代理只是可选的绕行通道，不是更稳的默认项。看到 `SSL_ERROR_SYSCALL` 就退回直连，
> 别在代理上反复重试；`netstat` 里的 LISTENING 只能说明进程活着，不能说明 git 能穿过它。

### 12.3 `git diff` 整篇都变：多半是换行符

git 里存的是 LF，而 Windows 编辑器保存可能写成 CRLF，于是 `git diff` 显示整文件重写。
先确认差异性质：

```bash
git diff --ignore-cr-at-eol --stat     # 若缩成几行，说明差异全是行尾
```

确认后把工作区文件转回 LF（保留内容）再提交，避免历史里出现整篇重排的提交：

```python
b = open(path, 'rb').read()
open(path, 'wb').write(b.replace(b'\r\n', b'\n'))
```

想长期固定：仓库加 `.gitattributes`（`* text=auto eol=crlf` + `*.sh text eol=lf`）并
`git add --renormalize .`（仓库存 LF、本机检出 CRLF），或在 VS Code 里设 `"files.eol": "\n"`。

#### 12.3.1 已落地（2026-11-13，C:\Workspace\10.it 全仓）

Java、Python、AI、knowledge_engineering、mind-sync 五个仓库都已加 `.gitattributes`：

```gitattributes
* text=auto eol=crlf

*.sh *.bash Makefile makefile *.mk Dockerfile *.dockerfile docker-compose*.yml text eol=lf
*.png binary
# 其余常见二进制类型同理
```

提交信息统一为 `chore: 统一换行符（仓库存 LF，检出 CRLF）`。效果：仓库里是 LF，本机检出是 CRLF。

两个 git 行为要知道（git 2.56.0.windows.4.niugit 上实测）：

1. `git checkout-index -a -f` 对 stat 与索引一致的文件**不会重写**，所以不转 CRLF。需要先 `git ls-files -z | xargs -0 touch` 再 checkout。
2. 转成 CRLF 后 `git status` 可能残留假的 ` M`，此时 `git diff` 为空、`git hash-object --path=<f> <f>` 与 `HEAD:<f>` 一致。
   再跑一次 `git add --renormalize .` 即可清掉（内容不进入暂存区）。

验证命令：

```bash
git ls-files --eol | head          # i/lf  w/crlf 表示转换生效
git status --porcelain             # 应为空（未跟踪文件除外）
```


---

## 十三、在 Cursor / VS Code 里操作

侧栏 **源代码管理**（`Ctrl+Shift+G`）可暂存、提交、拉取、推送；命令面板搜 `Git: Pull` / `Git: Push` / `Git: Sync`。

快捷键详见 [vscode_shortcuts_windows.md](vscode_shortcuts_windows.md) 第六节；命令行流程见本文。

---

## 十四、与 mind-sync 的 GitHub 源

mind-sync 的 `sources.yaml` 里 `type: github` 会在同步时 **shallow clone/pull** 到 `sources/<id>`，不是替代你日常开发用的 `git` 流程。配置说明见 mind-sync 仓库 `docs/SOURCES.md`。

---

## 配图索引

| 文件 | 说明 |
|------|------|
| [images/git-three-areas.png](images/git-three-areas.png) | 三区结构 |
| [images/git-interactive-mode.png](images/git-interactive-mode.png) | 交互式 add/reset/checkout |
| [images/git-branches-head.png](images/git-branches-head.png) | 分支与 HEAD |
| [images/git-diff-flow.png](images/git-diff-flow.png) | Diff 与检出流向 |

详见 [images/README.md](images/README.md)。

---

## 参考链接

- [Pro Git（中文版）](https://git-scm.com/book/zh/v2)
- [GitHub Docs - Git 备忘](https://docs.github.com/en/get-started/git-basics/git-cheatsheet)
- [GitHub CLI manual](https://cli.github.com/manual/)
