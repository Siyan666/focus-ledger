# Focus Ledger Privacy Policy

Last updated: February 26, 2026

Focus Ledger is a browser extension for personal time tracking. We are committed to keeping your data private.

## What data we process
- Browsing context needed for tracking active website time (domain + URL path/query tokens).
- Limited page metadata used for local categorization only (`title`, `meta description`, first `h1`).
- Category preferences you set (e.g., Work, Learn, Entertainment).
- Aggregated time records by day.

## Where data is stored
- All tracking data is stored locally in your browser using `chrome.storage.local`.
- We do not operate a backend server for this extension.

## Data sharing and selling
- We do not sell your data.
- We do not share your data with advertisers.
- We do not transfer your data to third parties.

## Data retention and deletion
- Data stays on your device until you delete it.
- You can clear history at any time using the extension's `Clear History` button.
- Removing the extension may remove local extension data according to Chrome behavior.

## Permissions usage
- `storage`: save local tracking data and category rules.
- `tabs`: detect active tab/domain for time tracking.
- `idle`: pause tracking when user is idle.
- `alarms`: periodic flush to keep timing accurate.
- Content script (`http://*/*`, `https://*/*`): read low-risk page metadata (`title`, `meta description`, first `h1`) for local-only categorization.
- YouTube content script (`*://*.youtube.com/*`): detect playback state so passive video watching can be measured accurately.

## Children's privacy
This extension is not directed to children under 13.

## Contact
If you have privacy questions, contact:

![Contact email](../assets/contact-email.svg)

---

## 中文版本

最近更新：2026-02-26

Focus Ledger 是一款个人时间追踪扩展。我们重视你的隐私。

### 我们处理哪些数据
- 为计时和分类所需的浏览上下文（域名 + URL path/query token）。
- 仅用于本地分类的有限页面元信息（`title`、`meta description`、首个 `h1`）。
- 你手动设置的网站分类（如工作/学习/娱乐）。
- 按天聚合的时长数据。

### 数据存储位置
- 所有数据仅保存在浏览器本地（`chrome.storage.local`）。
- 本扩展不提供后端服务器。

### 数据共享与售卖
- 不售卖数据。
- 不与广告商共享数据。
- 不向第三方传输你的数据。

### 数据保留与删除
- 数据默认保留在你的设备中，直到你主动删除。
- 你可随时通过扩展中的 `Clear History` 清空历史。
- 卸载扩展后，本地扩展数据会按 Chrome 机制处理。

### 权限用途
- `storage`：保存本地账本与分类规则。
- `tabs`：识别活动标签页/域名并计时。
- `idle`：用户闲置时暂停计时。
- `alarms`：定时落账，提升计时准确性。
- 通用内容脚本（`http://*/*`, `https://*/*`）：读取低风险页面元信息（`title`、`meta description`、首个 `h1`）仅用于本地分类。
- YouTube 脚本（`*://*.youtube.com/*`）：识别播放状态，避免看视频时被误判为闲置。

### 联系方式
隐私问题请联系：

![联系邮箱](../assets/contact-email.svg)
