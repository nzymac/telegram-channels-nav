# 安全审查报告（SECURITY-REVIEW）

**审查对象**：`telegram-channels-nav` ← [TGrpg/awesome-telegram](https://github.com/TGrpg/awesome-telegram) @ `89b816da5f9de7bc1d8c365734afa8ab132e965a`
**审查日期**：2026-12-01
**审查结论**：🟢 代码无恶意 / 🟠 内容质量与许可限制

## 审查范围

3 个 README（导航列表）、2 个 .mjs 生成脚本、2 个 GitHub Actions。

## 扫描方式

1. 全量文本模式匹配：硬编码密钥（AWS/GitHub/Slack/Google/Stripe/Telegram/OpenAI/私钥块/URL 内嵌凭据等 11 类规则）
2. 危险行为模式：`curl|bash`、`wget|sh`、`base64 -d|sh`、`eval/exec`、`os.system`、`shell=True`、`pyautogui`、证书校验关闭、反弹 shell、crontab/systemd 持久化、启动文件篡改
3. 外联域名提取与分类（数据外传端点、追踪广告、可疑 TLD、挖矿、CDN 分发）
4. 安装钩子核查：npm `pre/postinstall`、`setup.py` 自定义命令、Dockerfile 远程脚本、GitHub Actions 权限与 secrets 使用
5. 依赖清单核查：`requirements.txt` / `package.json` / `setup.py`
6. 人工复核命中的每个高危项（区分真实风险与模式误报）

## 发现

- `scripts/generate.mjs` 只从 `https://tgbox.cc/data/awesome.json` 拉取公开数据并生成本地 Markdown，无第三方依赖、无网络回传、无 install hook —— 代码侧安全。
- 原仓库的 `.github/workflows/update.yml` 拥有 `contents: write` 权限且每天定时拉取 tgbox.cc 数据后**自动 commit 并 push**。这是一条无人值守的自动写入链路，若直接沿用会让第三方站点持续改写本仓库内容。
- 列表内容为 CC BY-NC-ND 4.0：**禁止商用、禁止改编（NoDerivatives）**，只允许署名原样转发。
- 导航内含 2208 条 tgbox.cc 外链与 164 条 t.me 链接，指向的频道/群组由第三方提交并审核，存在诈骗、垃圾信息与已失效链接的风险。

## 移植时已执行的动作

- **已删除** `.github/workflows/update.yml`（自动写入型工作流），保留只读的 `test.yml`。
- 3 个 README 内容**一字未改**（ND 协议要求不得改编），署名与许可声明原样保留。
- 新增的 PORTING-NOTES.md / SECURITY-REVIEW.md 为本次新增文件。

## 使用建议与残留风险

- 加入群组前自行判断，谨慎授权「管理员」权限与敏感授权。
- 不要在陌生 Bot 中输入钱包私钥、助记词、身份证或银行卡信息。
- 若要自建自动更新，请自行改写生成逻辑并避免沿用上游的自动 push 权限。

---
*本报告由自动化扫描 + 人工复核生成；扫描脚本与原始结果留存于本地迁移工作目录。*
