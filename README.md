# daily-log

一个用 GitHub Actions 自动维护的每日活跃记录。

- 每天 UTC 00:05（新加坡时间 08:05）由 workflow 自动向 `log.md` 追加当天日期并提交
- 也可以随时在 Actions 页面手动点 **Run workflow**
- 手动改 `.github/workflows/daily-activity.yml` 里的 `cron` 即可调整执行时间

主主页：https://github.com/LLLLLZ-529
