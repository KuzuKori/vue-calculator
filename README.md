# vue-calculator

基于 Vue 3 + Vite 还原 Windows 11 标准模式计算器的网页版（浅色主题）。

## 技术栈

- Vue 3.5（Composition API，`<script setup>`）
- Vite 6
- Node.js 20
- 无其他运行时依赖
- 图标使用 Windows 自带的 `Segoe Fluent Icons` 字体

## 运行方式

```bash
npm install      # 安装依赖
npm run dev      # 启动开发服务器
npm run build    # 产出 dist 目录
npm run preview  # 预览构建产物
```

## 功能清单

以下功能均已实现，并与 Windows 11 真机逐项对照：

- 四则运算、连按等号重复上一步运算、运算优先级按输入顺序（与 Win11 标准模式一致）
- 百分号按 Win11 规则（加减时取前一个操作数的百分之几，乘除时为当前值除以 100）
- 一元函数键 `1/x`、`x²`、`²√x`，表达式行以 `sqr(x)` / `1/(x)` / `√(x)` 形式显示
- 除数为零、负数开方等错误状态与提示文案
- 显示区最多 15 位有效数字，超长数字自动缩小字号，极大值切换为科学计数法
- 历史记录面板：记录、滚动、点击复现、清空，最新记录在最上方
- 键盘输入：数字、`+` `-` `*` `/`、`Enter`（等号）、`Backspace`、`Esc`（清零）、`%`
- Windows 11 浅色主题外观：标题栏与应用头部、显示区、按键配色与悬停 / 按下状态、等号键强调色取自系统强调色

## 范围说明

当前仅实现标准模式。以下内容明确未实现：

- 科学、程序员、日期计算等其它模式
- 内存键（`MC`、`MR`、`M+`、`M−`、`MS`）
- 导航菜单
- 置顶小窗
- 深色主题

标题栏的最小化 / 最大化 / 关闭按钮仅为外观，不具备窗口控制功能。

## 项目结构

```text
vue-calculator/
├── src/
│   ├── components/
│   │   └── Calculator.vue    # 全部界面与逻辑所在
│   ├── App.vue               # 入口布局
│   └── style.css             # 全局基线样式
├── ai-records/               # 与 AI 工具的完整对话记录（按五个阶段分文件）
│   ├── 00-需求拆解.md
│   ├── 01-布局阶段.md
│   ├── 02-逻辑阶段.md
│   ├── 03-样式阶段.md
│   └── 04-文档阶段.md
├── package.json
└── README.md
```

- `src/components/Calculator.vue`：全部界面与逻辑所在。
- `src/App.vue` 与 `src/style.css`：入口布局与全局基线样式。
- `ai-records/`：存放与 AI 工具的完整对话记录，按需求拆解、布局、逻辑、样式、文档五个阶段分文件。

## 开发过程说明

项目按 **布局 → 逻辑 → 样式 → 文档** 四个阶段推进。

- Git 提交以小颗粒度、一次提交只做一件事为原则。
- 提交信息遵循 Conventional Commits 规范，使用 `chore` / `feat` / `fix` / `style` / `docs`。
- 每一阶段末尾以 `docs(ai)` 提交归档该阶段的 AI 对话记录。

## 运行环境提示

图标字体依赖 Windows 10 / 11 自带的 `Segoe Fluent Icons`（回退 `Segoe MDL2 Assets`）。在非 Windows 系统上，图标可能显示为方框。
