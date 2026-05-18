# 知道APP - 产品规格说明书

## 1. Concept & Vision

**知道** — 一个融合智能问答与资讯浏览的AI助手应用。设计理念取自"孔雀绿"的生命力与智慧感，结合东方水墨的留白美学，打造一个**清新、智能、可信赖**的移动体验。界面如流水般自然，交互如呼吸般轻盈。

## 2. Design Language

### Aesthetic Direction
**"翠池盈影"** — 灵感来自孔雀石的自然纹理与清晨露珠的晶莹感。清新而不冷淡，高级而不疏离。

### Color Palette
```css
--primary: #00C2CC;        /* 孔雀绿 - 主色 */
--primary-light: #33D4DA;  /* 浅孔雀绿 */
--primary-dark: #009A9F;   /* 深孔雀绿 */
--secondary: #FB9851;      /* 金桔色 - 强调 */
--accent: #FFB74D;         /* 琥珀橙 */
--bg-primary: #F8FFFE;     /* 极浅青白 */
--bg-secondary: #EDFDFD;    /* 薄荷奶白 */
--bg-card: #FFFFFF;        /* 纯白卡片 */
--text-primary: #1A2F2F;    /* 深青灰 */
--text-secondary: #5A7070;  /* 中青灰 */
--text-muted: #8FA5A5;     /* 浅青灰 */
--border: rgba(0, 194, 204, 0.15);
--glass: rgba(255, 255, 255, 0.85);
--shadow: 0 8px 32px rgba(0, 194, 204, 0.12);
```

### Typography
- **Display**: "Noto Serif SC" (700) — 标题，品牌感
- **Body**: "Noto Sans SC" (400/500) — 正文，清晰易读
- **Mono**: "JetBrains Mono" — 代码/数字

### Spatial System
- Base unit: 8px
- Card padding: 20px
- Section gap: 24px
- Border radius: 16px (cards), 24px (buttons), 50% (avatars)

### Motion Philosophy
- **Page transitions**: 300ms ease-out slide
- **Element entrance**: staggered fade-up (50ms delay between items)
- **Micro-interactions**: 150ms scale/brightness on tap
- **Loading**: pulse + rotate gradient shimmer
- **Tab switch**: smooth color fill with scale bounce

### Visual Assets
- **Icons**: Phosphor Icons (light weight) — 圆润而不幼稚
- **Decorative**: 孔雀石纹理SVG背景，波浪分割线
- **Avatar**: 渐变圆角矩形 + initials
- **Empty states**: 定制插画风格SVG

## 3. Layout & Structure

### Mobile-first (375px baseline)
```
┌─────────────────────────────┐
│  Status Bar (safe area)    │
├─────────────────────────────┤
│                             │
│       Content Area          │
│    (scrollable, 100vh)      │
│                             │
│                             │
├─────────────────────────────┤
│    Bottom Tab Bar           │
│  [首页] [AI问答] [我的]      │
└─────────────────────────────┘
```

### Tab Structure
1. **首页** — 资讯流 + 搜索入口
2. **AI问答** — 智能对话主界面
3. **我的** — 用户中心 + 会员购买

## 4. Features & Interactions

### 首页 (Home)
- **搜索栏**: 圆角输入框，点击展开全屏搜索overlay
- **快捷入口**: 4个功能按钮网格 (AI搜索/资讯/天气/翻译)
- **资讯卡片**: 图片 + 标题 + 来源 + 时间，支持下拉刷新
- **点击卡片**: 展开详情页

### AI问答 (Main)
- **对话界面**: 气泡式聊天，AI在左，用户在右
- **输入区**: 底部固定输入框 + 发送按钮
- **欢迎态**: 特色问候语 + 推荐问题chips
- **思考动画**: 三个点脉冲 + "正在思考..."
- **回复完成**: 卡片式答案，带复制/分享按钮

### 我的 (Profile)
- **用户卡片**: 头像 + 昵称 + 会员状态badge
- **会员 Banner**: 促销卡片，"12元/年"突出显示
- **功能列表**: 设置/帮助/关于我们等
- **会员购买 Modal**: 价格 + 确认按钮

### States
- **Loading**: shimmer骨架屏
- **Empty**: 插画 + 文案引导
- **Error**: toast提示 + 重试按钮

## 5. Component Inventory

### TabBar
- Height: 60px + safe-area
- Background: glass effect with blur
- Active: 孔雀绿图标 + 文字 + subtle scale
- Inactive: 灰色图标 + 文字

### SearchBar
- Height: 48px
- Background: rgba(0,194,204,0.08)
- Border: 1px solid var(--border)
- Focus: border-color var(--primary), shadow glow

### NewsCard
- Image: 16:9 aspect ratio, rounded-lg
- Title: 2-line clamp
- Meta: 来源 + 时间
- Hover: translateY(-2px) + shadow increase

### ChatBubble
- User: 孔雀绿背景，白色文字，右对齐
- AI: 白色背景，深灰文字，左对齐，带尾巴三角
- Max-width: 85%

### InputBar
- Height: 52px
- Border-radius: 26px
- Send button: 孔雀绿圆形按钮

### MemberCard
- Gradient background (孔雀绿渐变)
- Price highlight: 金桔色
- CTA button: 高对比度

### BottomSheet/Modal
- Backdrop: rgba(0,0,0,0.4) blur
- Content: 白色圆角卡片，从底部滑入
- Drag indicator: 灰色小条

## 6. Technical Approach

### Stack
- Pure HTML/CSS/JavaScript (no framework — single file for simplicity)
- CSS Custom Properties for theming
- CSS Grid + Flexbox for layout
- IntersectionObserver for scroll animations
- LocalStorage for persistence

### Architecture
- Single `index.html` file
- Inline CSS in `<style>`
- Inline JS in `<script>`
- Modular functions for each component
- Event delegation for performance

### Data (Mock)
- Static news data array
- Simulated AI responses with typing effect
- LocalStorage for user preferences
