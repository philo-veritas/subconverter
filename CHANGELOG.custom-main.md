# custom/main Changelog

记录 `custom/main` 相对上游 `master` 的本地定制改动。

## Unreleased

### Added
- 新增仓库根目录 `AGENTS.md`，固化 fork/upstream、`custom/main` 和 feature 分支工作流。
- 新增根目录 `Dockerfile` 与 `.dockerignore`，按官方镜像思路构建当前 fork 的源码。

### Changed
- 修正 Surge 导出中的 Hysteria2 节点格式，输出 `hysteria2` 类型。
- 为 Hysteria2 的 Surge 导出补充 `sni`、`salamander-password`、`port-hopping` 和 `port-hopping-interval` 映射。
- 修复 Hysteria2 的 `download-bandwidth` 导出拼接错误。
