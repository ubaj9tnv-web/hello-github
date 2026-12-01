# hello-github

我的第一个 GitHub 仓库，由 WorkBuddy 协助搭建。

## 这是什么

一个用来跑通完整流程的练手仓库：本地提交 -> 连接远程 -> 推送成功。
跑通之后，这个仓库就是你的"样板间"，以后新项目照着它复制就行。

## 当前状态

- 本地 Git 仓库：已初始化，分支 `main`
- 提交身份：已配置（GitHub 提供的匿名邮箱，不暴露真实邮箱）
- 远程仓库：`git@github.com:ubaj9tnv-web/hello-github.git`
- SSH 密钥：已生成，等待添加到 GitHub

## 常用命令

```bash
git status          # 看有哪些改动
git add .           # 把改动加入暂存区
git commit -m "说明"  # 存一次快照
git push            # 推到 GitHub
git pull            # 把 GitHub 上的改动拉回本地
```

更多命令见 [docs/getting-started.md](docs/getting-started.md)。

## 目录说明

```
hello-github/
├── README.md               # 你正在看的这个文件
├── .gitignore              # 告诉 Git 哪些文件不用管
└── docs/
    └── getting-started.md  # 新手命令速查
```
