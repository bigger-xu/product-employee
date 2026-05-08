# AGENTS.md

**航空物流货代系统 HTML 原型项目**

## 快速开始

```bash
# 直接在浏览器打开
open pages/warehouse/pre-warehouse-receipt.html

# 或启动本地服务器（如需 CORS）
python3 -m http.server 8080
# 访问 http://localhost:8080/pages/warehouse/pre-warehouse-receipt.html
```

## 技术栈

- 原生 HTML + JavaScript（无框架）
- Tailwind CSS CDN: `https://cdn.tailwindcss.com`
- Font Awesome CDN: `https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css`
- 所有代码内联（无独立 .css/.js 文件）

## 两种 UI 模式

### 1. 仓库/管理端（桌面端）

参考：`pages/warehouse/pre-warehouse-receipt.html`

- 顶部导航栏：固定 `h-16 bg-blue-900`（64px）
- 左侧菜单：固定 `w-60`（240px），主内容区 `ml-60`
- 数据表格 + 分页
- 弹窗：切换 `hidden` 类 + `flex`

### 2. 司机端（移动端）

参考：`pages/driver/index.html`

- 全屏移动端优先布局
- `maximum-scale=1.0, user-scalable=no` 视口
- localStorage 状态持久化
- 大触摸区域适合手机操作

## 已验证的文件结构

```
pages/
├── driver/                    # 司机端移动端
│   ├── index.html            # 首页（含车牌绑定）
│   ├── booking.html          # 司机预约
│   ├── booking-records.html  # 预约记录
│   ├── task-list.html        # 任务列表
│   └── profile.html         # 个人信息
└── warehouse/               # 仓库端桌面端
    ├── pre-warehouse-receipt.html  # 前置仓收货
    └── warehouse-dashboard.html    # 仓库仪表板
```

## UI 规范（强制）

### 颜色

| 元素 | Tailwind 类名 |
|---------|----------|
| 主色 | `bg-blue-600` (#3182ce) |
| 成功 | `bg-green-600` (#38a169) |
| 警告 | `bg-yellow-600` (#d69e2e) |
| 危险 | `bg-red-600` (#e53e3e) |
| 导航栏 | `bg-blue-900` (#1a365d) |

### 状态标签（CSS）

```css
.status-pending   { background: #fef3c7; color: #92400e; }
.status-receiving { background: #dbeafe; color: #1e40af; }
.status-completed { background: #d1fae5; color: #065f46; }
.status-exception { background: #fee2e2; color: #991b1b; }
```

### 弹窗模式

```html
<div id="modalId" class="fixed inset-0 bg-black bg-opacity-50 hidden items-center justify-center z-50">
  <div class="bg-white rounded-lg w-[800px]">...</div>
</div>
<script>
function openModal(id) {
  document.getElementById(id).classList.remove('hidden');
  document.getElementById(id).classList.add('flex');
}
function closeModal(id) {
  document.getElementById(id).classList.add('hidden');
  document.getElementById(id).classList.remove('flex');
}
</script>
```

## 业务领域

### ID 编号规则

| 类型 | 格式 | 示例 |
|------|--------|---------|
| 订舱号 | BK + 年月日 + 序号 | BK202504160001 |
| 入仓单号 | IN + 年月日 + 序号 | IN202504160001 |
| 费用单号 | FE + 年月 + 序号 | FE20250400001 |

### 机场（IATA 代码）

PVG（上海浦东）、PEK（北京）、CAN（广州）、LAX（洛杉矶）、JFK（纽约）、FRA（法兰克福）

### 业务流程

**空运出口**：订舱 → 提箱 → 报关 → 装板 → 起飞 → 清关 → 派送
**空运进口**：预报 → 清关 → 缴税 → 提货 → 派送

### 司机端业务逻辑

**任务列表打卡流程**：
- 司机点击任务进入详情页
- 底部显示打卡按钮：已到达 → 开始装货 → 已装货 → 运输中 → 已送达 → 卸货完毕
- 每个状态需要记录时间戳
- 状态只能顺序推进，不可后退

**数据来源与分配规则**：
- 司机端数据来自后台 SaaS 系统的派送服务
- 订单生成派送单 → 派送单分配给司机 → 司机才能看到任务
- **重要**：一个车单可以分配给多个司机，所以不同司机可能看到相同任务
- 任务状态由第一个接单的司机更新，其他司机任务自动失效或同步状态

**预约逻辑**：
- 预约仅针对前置仓送货场景
- 预约来源：
  1. 从任务快捷填充（从已分配的车单带入）
  2. 手动填写
  3. 扫码入仓通知书自动填充（扫描二维码识别）

## 技能配置（自动加载）

- `.opencodes/skills/html-prototype.json` - 页面生成模板
- `.opencodes/skills/data-mock.json` - 模拟数据模板

## 注意事项

- 所有 UI 文本使用简体中文
- 表格数据为硬编码模拟数据（无后端）
- 文件命名：kebab-case（短横线式）
- 响应式：1920×1080 为主，最小支持 1366×768