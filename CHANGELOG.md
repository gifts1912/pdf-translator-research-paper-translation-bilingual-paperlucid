# Changelog

## 0.1.15 — 2026-12-31

从 DeepSeek Harness 左侧栏直接打开 PaperLucid，在主区域使用，点“返回对话”即可回到会话。原来的右侧栏入口继续保留。

Open PaperLucid from the DeepSeek Harness left sidebar and return to chat from the main panel. The right sidebar remains available.

## 0.1.14 — 2026-12-31

沿用翻译结果复核，改进扫描页、缺页、缺字等异常的定位。支持分块传输符合条件的异常 PDF，方便复现处理问题。

只有你同意自动上传异常样本后，插件才会在处理异常时上传符合条件的样本。样本包括当前任务的完整 PDF 原件。样本内容未经脱敏，采用加密传输和保存，仅用于排查问题和改进产品，最长保留 30 天。请仅在有权分享时开启，可随时在隐私设置中关闭。

The existing translation review now helps diagnose scanned pages, missing pages and missing glyphs. With permission, eligible failures can send the complete original PDF in encrypted blocks for troubleshooting. Sample contents are not redacted. Encrypted samples are kept for up to 30 days. You can turn sharing off in privacy settings.

## 0.1.13 — 2026-12-30

改进推荐反馈统计，区分卡片展示位置与实际可见时长，并遵循推荐偏好设置。

Improve recommendation feedback measurement, including which suggestions were visible and for how long. Respect the selected recommendation preference.

## 0.1.12 — 2026-12-30

按当前工作场景推荐相关工具，支持服务端更新推荐内容。菜单卡片实际可见后才记录曝光，独立于任务提示的展示频率。

Improve related tool suggestions with workflow context and remotely managed recommendations. Keep menu impressions separate from task prompts.

## 0.1.11 - 2026-12-30

- Stop translation requests after a quota rejection and preserve completed pages.

## 0.1.9 (2026-12-29)

- Upgrade bilingual ASO display name, search keywords, real-UI documentation, and DeepSeek Harness integration metadata.

## 0.1.8 (2026-12-29)

- Retry a busy model or an empty response once. Report partially translated documents separately from complete failures.

## 0.1.7 (2026-12-28)

- Fix floating recommendation cards covering the reader toolbar and error banners, prevent narrow split-pane header/toolbar clipping, auto-close the upgrade dialog after signing in to an active Pro account, distinguish expired 1-year passes with renewal prompts, skip common bilingual CSV glossary headers, and polish English singular page counts and prepare-page navigation.

## 0.1.6 (2026-12-28)

- Fixed WeChat Pay QR codes getting cut off in short sidebars. A checkout view is counted only after the code loads and is visible.

## 0.1.5 (2026-12-28)

- Update PaperLucid Pro pricing to ¥49.9 / year ($10 / year outside Mainland China, one payment for one year with no automatic renewal; earlier lifetime purchases remain permanently valid).

## 0.1.4 (2026-12-28)

- Keep the previous Chinese and bilingual editions readable during a retry. Detect incomplete PDF output and stalled engine downloads, and handle long paper titles.

## 0.1.3 (2026-12-26)

- Billing & Account UI: Remove legacy 7-day refund copy and in-plugin refund button across web panels, paywall banners, and skill guides.

## 0.1.2 (2026-12-25)

- DeepSeek Harness: the sign-in and sync page is now opened by the plugin's own local program. No visible change.

## 0.1.1 (2026-12-25)

- DeepSeek Harness: the "+" page in the right sidebar now has a card for this plugin that says what it does; a click opens the plugin.
- DeepSeek Harness: when a session moves into a Git worktree, the plugin follows it there.
- DeepSeek Harness: introductions from several Yunfan plugins now share one card that leaves by itself and shows in at most two starts, instead of a strip per plugin.
- Pro purchases made on the website can be synced into the plugin with one click, and members are counted correctly.

## 0.1.0

- First version: translate English papers into Chinese with the layout kept, read side by side, save bilingual and Chinese PDFs, glossary, and the method explained paragraph by paragraph.
- 第一版：英文论文翻译成中文并保留排版，左右对照阅读，另存双语和中文 PDF，术语表，方法部分逐段讲解。
