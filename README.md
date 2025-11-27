# Leaderboard - 龙虎榜数据处理系统

## 项目简介

Leaderboard 是一个用于处理和展示股票市场龙虎榜数据的系统。项目专注于数据采集、处理、格式化和展示，为投资者和分析师提供清晰、易用的数据查看工具。

## 项目状态

🚀 **当前阶段**：项目初始化  
📊 **完成度**：5%  
📅 **开始日期**：2025-11-27

## 项目结构

```
leaderboard/
├── .cursorrules           # Cursor AI 项目智能配置
├── memory-bank/           # Memory Bank 文档系统
│   ├── projectbrief.md    # 项目概述
│   ├── productContext.md  # 产品上下文
│   ├── techContext.md     # 技术上下文
│   ├── systemPatterns.md  # 系统架构模式
│   ├── activeContext.md   # 当前工作上下文
│   └── progress.md        # 项目进度追踪
└── README.md             # 本文件
```

## 核心特性（规划中）

### 数据处理
- 📥 多源数据采集
- 🔄 智能数据处理
- ✨ 数据验证与清洗
- 💾 数据存储管理

### 格式化输出
- 📝 标准化 Markdown 格式
- 📋 自定义模板支持
- 🎨 清晰的数据展示
- 📤 便捷的数据导出

### 用户体验
- 🚀 快速响应（<2秒）
- 🎯 简洁直观的界面
- 🔍 强大的查询功能
- 📊 数据统计分析

## Markdown 格式规范

本项目使用标准化的 Markdown 格式输出龙虎榜数据：

```markdown
## 主体名称

**买入：**
- 股票名称 金额（万元）
- 股票名称 金额（万元）

**卖出：**
- 股票名称 金额（万元）
```

**示例**：

## 中信证券杭州延安路营业部

**买入：**
- 贵州茅台 3,245.67万元
- 宁德时代 2,156.89万元

**卖出：**
- 五粮液 1,234.56万元

## 快速开始

### 前置要求
- 待定（技术栈确定后更新）

### 安装
```bash
# 克隆项目
git clone <repository-url>
cd leaderboard

# 安装依赖（待定）
# pip install -r requirements.txt
```

### 使用
```bash
# 运行示例（待实现）
# python main.py
```

## 开发指南

### 开发规范
- 所有文档和注释使用中文
- 代码遵循相应语言的标准规范
- 提交信息使用中文
- 保持 Memory Bank 文档更新

### 工作流程
1. 开始工作前阅读 `memory-bank/activeContext.md`
2. 完成工作后更新相关文档
3. 重要变更时更新 `.cursorrules`

## Memory Bank 系统

本项目使用 Memory Bank 文档系统来保持项目上下文的连续性。所有重要的项目信息都记录在 `memory-bank/` 目录下。

### 核心文档
- **projectbrief.md** - 项目的基础定义和目标
- **productContext.md** - 产品愿景和用户需求
- **techContext.md** - 技术选型和开发环境
- **systemPatterns.md** - 架构设计和模式
- **activeContext.md** - 当前工作重点和决策
- **progress.md** - 详细的进度追踪

### 更新时机
- 实现重要功能后
- 发现新的项目模式时
- 用户明确要求时
- 需要澄清上下文时

## 路线图

### 近期目标
- [ ] 确认需求细节
- [ ] 选择技术栈
- [ ] 设计系统架构
- [ ] 实现核心功能原型

### 中期目标
- [ ] 完成数据采集功能
- [ ] 实现格式化输出
- [ ] 建立数据展示界面
- [ ] 编写单元测试

### 长期目标
- [ ] 高级数据分析
- [ ] 可视化展示
- [ ] API 接口
- [ ] 自动化部署

## 贡献指南

### 参与方式
1. 提出问题和建议
2. 提交功能需求
3. 贡献代码（遵循项目规范）
4. 完善文档

### 代码提交
1. Fork 项目
2. 创建特性分支（`git checkout -b feature/功能名`）
3. 提交更改（`git commit -m '添加某功能'`）
4. 推送到分支（`git push origin feature/功能名`）
5. 创建 Pull Request

## 许可证

待定

## 联系方式

- 项目维护者：待定
- 问题反馈：待定

## 致谢

感谢所有为本项目做出贡献的开发者。

---

**最后更新**：2025-11-27  
**版本**：0.1.0 (初始化阶段)

---

## 快速链接

- [项目概述](memory-bank/projectbrief.md)
- [当前工作](memory-bank/activeContext.md)
- [项目进度](memory-bank/progress.md)
- [开发规范](.cursorrules)

