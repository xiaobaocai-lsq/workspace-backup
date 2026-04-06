# workspace-backup

小包菜 workspace 完整备份 (2026-04-06)

## 文件说明

### 源代码包 (约22MB)
- `workspace_code.tar.gz` — workspace 下所有源代码、文档（不含视频）

### 视频包 (约727MB，共10个分卷)
视频文件已上传 GitHub Release，请到以下地址下载：
https://github.com/xiaobaocai-lsq/workspace-backup/releases

或使用 CDN 分卷下载（可单独下载）：

| 分卷 | CDN 链接 |
|------|----------|
| Part 1 | https://cdn.hailuoai.com/mcp/cdn_upload/492328346218737664/382589431259536/1775445589_76d6e14c |
| Part 2 | https://cdn.hailuoai.com/mcp/cdn_upload/492328346218737664/382589431259536/1775445599_9b4f0a04 |
| Part 3 | https://cdn.hailuoai.com/mcp/cdn_upload/492328346218737664/382589431259536/1775445607_209f52ce |
| Part 4 | https://cdn.hailuoai.com/mcp/cdn_upload/492328346218737664/382589431259536/1775445614_abd02e21 |
| Part 5 | https://cdn.hailuoai.com/mcp/cdn_upload/492328346218737664/382589431259536/1775445639_64ebd693 |
| Part 6 | https://cdn.hailuoai.com/mcp/cdn_upload/492328346218737664/382589431259536/1775445646_7fad70c6 |
| Part 7 | https://cdn.hailuoai.com/mcp/cdn_upload/492328346218737664/382589431259536/1775445651_9b35b8be |
| Part 8 | https://cdn.hailuoai.com/mcp/cdn_upload/492328346218737664/382589431259536/1775445656_e6114ad9 |
| Part 9 | https://cdn.hailuoai.com/mcp/cdn_upload/492328346218737664/382589431259536/1775445676_c4bb28be |
| Part 10 | https://cdn.hailuoai.com/mcp/cdn_upload/492328346218737664/382589431259536/1775445681_d0a7a43e |

## 合并视频分卷

```bash
# 1. 下载所有 part 文件到同一目录
# 2. macOS / Linux / WSL：
cat workspace_videos_part_* > workspace_videos.tar.gz

# 3. 解压：
tar -xzf workspace_videos.tar.gz
```

## 主要内容

- `pg_tde_community/` — pg_tde 社区版透明数据加密扩展（PostgreSQL 17.9）
- `pg_tde_kernel/` — PostgreSQL 内核补丁（smgr_register API）
- `pg_tde_ppt/` — PPT 演示文稿
- `slides/` — 幻灯片
- `supabase-guide/` — 其他文档

## 生成时间

2026-04-06 UTC
