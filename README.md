# IPTV 定时更新触发器（GitHub Actions）

这个仓库只有一个作用：到点自动请求主机 `update.php`，让主机抓来源、探测线路并重新生成订阅文件。

- 触发时间：每 30 分钟一次（GitHub 自带定时，不占用您的电脑或青龙）。
- 手动触发：仓库页面 → Actions → IPTV 定时更新 → Run workflow。
- 触发地址：`http://iptv.opify.online/update.php?key=opify-iptv-2026`（已写在 workflow 里；如果在仓库 Settings → Secrets and variables → Actions → Variables 里新建 `IPTV_UPDATE_URL`，会优先用您填的）。
- 订阅地址（给酷9用）：`http://iptv.opify.online/all.txt`
- 管理面板：`http://iptv.opify.online/`（改订阅源清单、立即更新、改密码）。

注意：
1. GitHub 的定时任务在仓库 60 天没有任何提交时会自动暂停，重新点一次 Run workflow 或提交一次即可恢复。
2. GitHub 的定时不是精确到秒，偶尔会延迟几分钟到几十分钟，属于正常现象。
3. 这个仓库建议设为 Public（公开），Actions 分钟数不限；设为 Private 每月约 1500 分钟也在免费额度内。
