# china-invoice-skill

一个用于 **Google Antigravity** 的全局技能（Skill）：将账单照片或商品清单自动识别、校验金额、匹配 19 位「商品和服务税收分类编码」，经人工核对确认后，直接写入中国电子税务局（数电票）官方 Excel 导入模板并输出到桌面。（部分Ai应用可能需要自己手动下载）

## 包含文件

- `SKILL.md`：Antigravity 技能指令文件
- `resources/发票开具项目信息导入模板.xlsx`：电子税务局数电票项目明细官方导入模板

## 安装使用

将本仓库克隆到 Antigravity 等全局技能目录即可生效：

```bash
git clone https://github.com/leehogu834752185-png/china-invoice-skill.git ~/.gemini/config/skills/china-invoice-template
```

## 工作流程

1. 上传账单图片或发送商品明细。
2. Agent 自动提取「项目名称、数量、单价、金额」，校验数量 × 单价与合计，并匹配 19 位商品和服务税收分类编码。
3. **写入前强制确认**：以表格形式展示完整明细、税率/优惠政策类型及拟保存的桌面文件名，等待你核对确认。
4. 确认后基于内置官方模板写入 `.xlsx`（保留隐藏校验表、样式与下拉校验规则，编码以文本格式写入防止科学计数法）并输出到桌面。
