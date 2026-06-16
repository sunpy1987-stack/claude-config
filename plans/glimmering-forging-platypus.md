# 番茄钟桌面应用实现计划

## Context
用户需要一个桌面番茄钟软件，要求：
- 技术栈：Electron
- 功能：标准番茄钟（25分钟专注+5分钟休息，可设置长休息）+ 任务管理
- UI风格：简约现代
- 平台：Windows

## 技术方案

### 技术栈选型
| 类别 | 选择 | 理由 |
|------|------|------|
| 框架 | Electron 28+ | 成熟稳定 |
| 构建工具 | Vite + vite-plugin-electron | 快速HMR |
| UI框架 | React 18 | 生态成熟 |
| 语言 | TypeScript | 类型安全 |
| 状态管理 | Zustand | 轻量、TypeScript友好 |
| 样式 | Tailwind CSS | 快速开发 |
| 打包 | electron-builder | 成熟 |
| 存储 | electron-store | 专为Electron设计 |

### 项目结构
```
pomodoro-app/
├── package.json
├── vite.config.ts
├── tsconfig.json
├── src/
│   ├── main/           # Electron主进程
│   │   ├── index.ts
│   │   ├── ipc-handlers.ts
│   │   ├── tray.ts
│   │   └── window.ts
│   ├── preload/        # 预加载脚本
│   │   └── index.ts
│   └── renderer/       # React渲染进程
│       ├── App.tsx
│       ├── components/
│       │   ├── Timer/      (TimerDisplay, TimerControls, ProgressRing)
│       │   ├── Task/       (TaskList, TaskItem, TaskInput)
│       │   └── Settings/   (SettingsPanel)
│       ├── hooks/         (useTimer, useTasks, useSettings)
│       ├── store/         (timerStore, taskStore, settingsStore)
│       └── services/      (storage, notifications, audio)
└── resources/
    └── icon.ico
```

## 实现步骤

### 第一阶段：项目初始化
1. 初始化项目：package.json + Vite + Electron配置
2. 配置Tailwind CSS
3. 搭建主进程基础（窗口管理、IPC）
4. 配置electron-store

### 第二阶段：核心功能
1. **计时器模块**
   - 计时状态管理（focus/break/longBreak）
   - ProgressRing圆形进度条组件
   - 开始/暂停/跳过/重置控制

2. **任务管理模块**
   - 任务CRUD操作
   - 任务-番茄钟关联
   - 任务列表展示

3. **设置模块**
   - 专注/短休息/长休息时长配置
   - 自动开始开关
   - 通知和声音开关

### 第三阶段：系统集成
1. 系统托盘（后台运行、托盘菜单）
2. 系统通知
3. 提示音

### 第四阶段：打包发布
1. 配置electron-builder
2. 打包为.exe安装包

## 番茄钟状态机
```
focus (25min) → shortBreak (5min) → focus → shortBreak → ... → longBreak (15min)
                    ↑___________________________________________|
```

## 关键组件

| 组件 | 功能 |
|------|------|
| ProgressRing | SVG圆形进度条，颜色随模式变化 |
| TimerDisplay | 显示剩余时间、当前模式 |
| TimerControls | 开始/暂停/跳过按钮 |
| TaskList | 任务列表 + 番茄计数 |
| SettingsPanel | 设置项配置面板 |

## 验证方案
1. 运行 `npm run dev` 启动开发服务器
2. 测试计时器开始/暂停/重置
3. 测试番茄钟自动切换（focus→break→focus）
4. 测试任务创建、关联、完成
5. 测试设置保存和加载
6. 打包生成 .exe 并在Windows上运行测试