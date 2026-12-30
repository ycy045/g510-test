# g510-test

105 开发机（`g510-server`）的 Git 环境验证仓库。

## 用途

验证 105 开发机上 Git + GitHub SSH 免密推送链路是否完全可用：

- SSH 认证：账号 `ycy045`（ed25519 密钥 `~/.ssh/id_ed25519`）
- 提交身份：`ysq <2300755045@qq.com>`
- 远端地址自动改写：`https://github.com/...` → `git@github.com:...`

## 本机 Git 关键配置

| 配置项 | 值 | 说明 |
| --- | --- | --- |
| `init.defaultBranch` | `main` | 新仓库默认分支 |
| `core.quotepath` | `false` | 中文文件名正常显示 |
| `core.editor` | `nano` | 本机仅有 nano/vim/vi |
| `diff.algorithm` | `histogram` | diff 启发式算法 |
| `merge.conflictstyle` | `diff3` | 冲突标记显示共同祖先 |
| `push.default` | `simple` | 推送保持上游一致 |
| `push.autoSetupRemote` | `true` | 新分支首次 push 自动建 upstream |
| `pull.rebase` | `false` | 拉取默认走 merge |
| `fetch.prune` | `true` | 拉取时清理已删远端分支 |
| `rerere.enabled` | `true` | 复用冲突解决记录 |
| `url.*.insteadOf` | `https://github.com/` → `git@github.com:` | https 远端自动走 SSH |

## 常用别名

```bash
git st            # status -sb
git lg            # log --oneline --graph --decorate --all
git br            # branch -vv
git ci "msg"      # commit -m
git unstage       # restore --staged
git last          # log -1 HEAD --stat
```
