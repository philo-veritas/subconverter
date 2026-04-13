# AGENTS.md

## 第一性原理
以第一性原理工作：从问题本质出发，不从惯例或模板出发。

1. 动机或目标不清晰时，先讨论，不假设需求已经完整。
2. 目标清晰但路径非最优时，直接指出并给出更短、更低成本的方案。
3. 遇到问题追根因，不打补丁。每个决策都要能回答“为什么”。
4. 发现 XY 问题时主动挑战前提，而不是机械执行。
5. 输出只保留影响决策的信息，砍掉不改变结论的内容。

## Git 远端规则
- `origin` 必须指向 fork：`git@github.com:philo-veritas/subconverter.git`
- `upstream` 必须指向官方仓库：`https://github.com/tindy2013/subconverter.git`
- 所有推送默认发到 `origin`
- 所有上游同步都从 `upstream` 获取

推荐检查：

```bash
git remote -v
```

## 分支与开发流程
- `master` 只作为上游同步线，不承载本地定制开发
- `custom/main` 是长期定制集成主线
- 所有具体需求都从 `custom/main` 拉出 `feat/*` 或 `fix/*` 分支
- 功能完成后合并回 `custom/main`
- 不在 `master` 或 `custom/main` 上直接做功能开发
- 公共分支默认使用 `merge`，不要对公共历史做 `rebase` 或其他改写

推荐命名：
- `feat/<short-topic>`
- `fix/<short-topic>`

推荐流程：

```bash
git switch custom/main
git pull origin custom/main
git switch -c feat/<short-topic>
```

## 上游同步规则
- 先同步 `master`，再把上游更新合入 `custom/main`
- 不要跳过 `master` 直接把 `upstream/master` 合到功能分支
- 同步顺序固定：

```bash
git fetch upstream
git switch master
git merge upstream/master
git push origin master
git switch custom/main
git merge master
git push origin custom/main
```

## 本仓约束
- 当前仓库是 C++/CMake 项目，按现有构建方式工作
- Docker 构建优先使用仓库根目录 `Dockerfile`
- 未提交改动只能停留在 `feat/*` 或 `fix/*` 分支，不要长期挂在 `master` 或 `custom/main`
- 开始新需求前，先确认当前改动已经归属到正确分支
- 规则变更优先更新本文件，避免把流程约定散落在提交说明或口头沟通中
