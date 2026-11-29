# vendored: DailyCheckIn/checkin.py

- 来源: https://github.com/Maratrain/DailyCheckIn （MIT License，见同目录 LICENSE）
- 基线: 克隆于 2026-11-05（master HEAD，checkin.py 1507 行）
- 改动: 在 `mi_exchange_cookie_token` 中优先使用 `passport-api.mihoyo.com/account/ma-cn-session/app/exchange` 兑换 `cookie_token`（保留旧接口作为回退）；`mi_web_cookie` 兼容 `v2_` 前缀 `cookie_token`；运行时自动补全空的 `device_id` 并落盘
- 更新方法: 用上游新版 checkin.py 直接替换本文件即可；config.json/state.json 由运行时生成，不受影响
