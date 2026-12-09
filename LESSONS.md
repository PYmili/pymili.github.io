# LESSONS

## 2026-12-09 — GitHub Actions rsync 部署到自有服务器

**场景**：Astro 站点构建后，通过 rsync 将 `dist/` 同步到自有服务器的静态目录。

**根因 / 教训**：

- 目标目录属于 `root:root` 时，部署用户无法写入；CI 必须在同步前用 `test -w` 校验写权限。
- 服务器根分区 100% 满时不能部署；同步前用 `df -Pk` 检查剩余空间，工作流要求至少 300 MiB。
- CI 不要复用带口令的日常 SSH 密钥；使用专用、无口令的 ed25519 deploy key。
- `SSH_KNOWN_HOSTS` 优先；未配置时可用 `ssh-keyscan`，但属于首次信任（trust on first use）。
- 只在专用目录使用 `rsync --delete-after`，并排除 `.well-known/`，避免误删 ACME 等运行时文件。

**可执行检查**：

```bash
ssh ... "test -d '$DEPLOY_PATH' && test -w '$DEPLOY_PATH'"
ssh ... "df -Pk '$DEPLOY_PATH' | awk 'NR==2 {print \$4}'"
rsync -avz --delete-after --exclude='.well-known/' dist/ "$SSH_USER@$SSH_HOST:$DEPLOY_PATH/"
```
