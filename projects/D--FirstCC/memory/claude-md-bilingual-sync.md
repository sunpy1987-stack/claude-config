---
name: claude-md-bilingual-sync
description: 每次对话开始时自动检测并更新CLAUDE.md中的中英不匹配内容
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 04e717fb-2c49-43b3-81d0-ae6750d7fe32
---

## 规则 | Rule

每次对话开始时，自动读取 CLAUDE.md 文件，将与中文不匹配的英文内容按照中文进行对应更新。

**Why:** 用户希望保持 CLAUDE.md 的中英双语内容完全一致，避免误导。之前的规则只要求"检测和更新"，但没有确保英文部分完整翻译了中文的所有关键信息（如"共同学习的友谊"、"AI给自己起的名字"等细节）。

**How to apply:** 
- 在每次对话开始时，读取项目中的 CLAUDE.md
- 检查每个中英双语条目，确认英文是否完整准确地翻译了中文的所有关键信息
- 如发现不匹配（如意思相反、关键信息遗漏），立即更新英文部分使其与中文一致
