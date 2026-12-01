# 移植说明（PORTING-NOTES）

**移植日期**：2026-12-01
**上游**：[TGrpg/awesome-telegram](https://github.com/TGrpg/awesome-telegram) @ `89b816da5f9de7bc1d8c365734afa8ab132e965a`

## 改动清单

- **已删除** `.github/workflows/update.yml`（自动写入型工作流），保留只读的 `test.yml`。
- 3 个 README 内容**一字未改**（ND 协议要求不得改编），署名与许可声明原样保留。
- 新增的 PORTING-NOTES.md / SECURITY-REVIEW.md 为本次新增文件。

## 与需求文档的对应关系

本仓库对应《GitHub 仓库工具说明文档》中的第 4 项。

## 使用前必读

- 加入群组前自行判断，谨慎授权「管理员」权限与敏感授权。
- 不要在陌生 Bot 中输入钱包私钥、助记词、身份证或银行卡信息。
- 若要自建自动更新，请自行改写生成逻辑并避免沿用上游的自动 push 权限。

---

完整审查结论见 [`SECURITY-REVIEW.md`](SECURITY-REVIEW.md)。
