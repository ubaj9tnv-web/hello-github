# Git 入门速查

## 四个核心命令

| 命令 | 作用 | 记忆方式 |
|---|---|---|
| `git status` | 当前有哪些改动 | 随时看，不会搞坏东西 |
| `git add .` | 把改动放进暂存区 | "挑好要寄的东西" |
| `git commit -m "说明"` | 存一次快照 | "封箱贴标签" |
| `git push` | 推到 GitHub | "寄出去" |

## 与远程同步

```bash
git pull      # 先把别人的改动拉下来（多人协作时先做这步）
git push      # 再把自己的推上去
```

## 分支

```bash
git branch              # 看所有分支
git checkout -b feature # 新建并切换到 feature 分支
git checkout main       # 切回主分支
git merge feature       # 把 feature 合并进当前分支
```

## 常见情况

**提交前想撤回暂存**
```bash
git restore --staged 文件名
```

**改坏了想回到上次提交**
```bash
git restore 文件名
```

**看提交历史**
```bash
git log --oneline -10
```

## 三条铁律

1. 提交信息写清楚做了什么，别写 "update"、"fix"
2. 密钥、密码、`.env` 永远不要提交（`.gitignore` 已帮你挡掉常见项）
3. 不确定的时候先 `git status`，不要乱敲 `reset --hard`
