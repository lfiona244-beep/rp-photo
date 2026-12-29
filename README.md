# rp-photo — 角色相册库

角色扮演用的场景照片，通过 jsDelivr 显示到 RikkaHub 聊天。

- 仓库：https://github.com/lfiona244-beep/rp-photo
- CDN 基址：`https://fastly.jsdelivr.net/gh/lfiona244-beep/rp-photo@main/`
- 索引：`catalog.json`（每张图：id / file / what / note）

## 目录（`rp-photo --list` 同款）

- `pingzhou/` — 平洲玉器老街 5 张（雅余博客 2024-11 实拍游记）
- `yuehu/` — 映月湖公园 4 张（美篇《映月湖公园》2026-12-10 实拍）
- `pingzhougongyuan/` — 平洲公园 4 张（美篇《佛山平洲公园》实拍）
- `qiandenghu/` — 千灯湖夜景 4 张（美篇《美丽的千灯湖市政公园夜景》）
- `huicai/` — 河南烩菜 2 张（搜狐《实拍河南地道大烩菜》2019）

## 加新图

1. 把图放进对应目录，命名 `场景_序号.jpg`
2. 在 `catalog.json` 里登记：id / file / what / note
3. 提交推送到 GitHub（凭据在 `/workspace/.secrets/.git-credentials`）
4. 推完用 curl -L 测一次 `https://fastly.jsdelivr.net/gh/lfiona244-beep/rp-photo@main/<路径>`，200 才算能发（新图第一次会 301 跳 raw，跟随后 200 就行）

## 注意

- 本机到 jsDelivr 主域 cdn.jsdelivr.net 的路被挡（403），统一用 `fastly.jsdelivr.net`；换设备后先各测一次，哪条通用哪条
- 挑图标准：像路过顺手拍——无水印、无 logo、平视、构图随意、不露路人正脸
- 不放带真实人脸的图，角色不发自己的正脸照
- 图片来源与授权记在 `catalog.json` 的 source 字段
