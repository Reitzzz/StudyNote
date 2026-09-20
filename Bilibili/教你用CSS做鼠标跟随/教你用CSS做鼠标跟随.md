# 教你用纯 CSS 做鼠标跟随（3D 视差卡片倾斜）

> **视频来源**：[【【CSS案例赏析】教你用CSS做鼠标跟随】](https://www.bilibili.com/video/BV1XgPXzcEUa)  
> **作者**：元自软汤  
> **原作者**：UserNameSekhar on [uiverse.io](https://uiverse.io/UserNameSekhar/proud-mole-66)  
> **核心标签**：`CSS鼠标跟随` `3D倾斜` `透明网格` `兄弟选择器` `透视视差`

---

## 效果预览与设计亮点

![鼠标跟随3D视差卡片](./assets/mouse_follow_overview.jpg)

通常鼠标跟随或 3D 卡片悬停倾斜（3D Tilt Card）都需要挂载 JS 的 `mousemove` 监听器计算旋转角。本案例彻底打破常规，**纯用 CSS 实现了低开销、直观的 3D 鼠标方向跟随**。

### 核心亮点
1. **0 JS 监听器**：不消耗 JS 线程，无事件委托与节流防抖负担；
2. **透明网格探测区（Hover Grid）**：在卡片上方铺设一层 $3 	imes 3$ 透明网格，光标进入某个格子即触发对应方向的 3D 倾斜；
3. **同级兄弟选择器 / `:has()` 联动**：格子被 hover 时直接控制底层卡片主体的 `rotateX` 与 `rotateY` 参数。

---

## 一、透明网格布局设计

![透明网格触发区拆解](./assets/grid_trigger_zones.jpg)

```html
<div class="card-container">
  <!-- 1. 九宫格透明触发层（排在前面） -->
  <div class="trigger-grid">
    <div class="cell cell-1"></div>
    <div class="cell cell-2"></div>
    <div class="cell cell-3"></div>
    <div class="cell cell-4"></div>
    <div class="cell cell-5"></div>
    <div class="cell cell-6"></div>
    <div class="cell cell-7"></div>
    <div class="cell cell-8"></div>
    <div class="cell cell-9"></div>
  </div>

  <!-- 2. 被控制的 3D 卡片主体 -->
  <div class="card-body">
    <h3>3D TILT CARD</h3>
    <p>Pure CSS Mouse Tracking</p>
  </div>
</div>
```

---

## 二、CSS 3D 透视与联动规则

![CSS 倾斜联动参数](./assets/3d_tilt_css.jpg)

```css
.card-container {
  position: relative;
  perspective: 1000px; /* 开启 3D 透视视距 */
}

/* 九宫格网格容器覆盖于卡片上方 */
.trigger-grid {
  position: absolute;
  inset: 0;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-template-rows: repeat(3, 1fr);
  z-index: 2;
}

.card-body {
  transition: transform 0.3s cubic-bezier(0.2, 0.8, 0.4, 1);
  transform-style: preserve-3d;
}

/* =========================================
   利用兄弟选择器或 :has() 实现各方向倾斜
   ========================================= */

/* 左上角（cell-1）触发：向左上方仰起 */
.trigger-grid:has(.cell-1:hover) ~ .card-body,
.cell-1:hover ~ .card-body {
  transform: rotateX(12deg) rotateY(-12deg);
}

/* 正上方（cell-2）触发：向前俯仰 */
.trigger-grid:has(.cell-2:hover) ~ .card-body {
  transform: rotateX(12deg) rotateY(0deg);
}

/* 右上角（cell-3）触发：向右上方仰起 */
.trigger-grid:has(.cell-3:hover) ~ .card-body {
  transform: rotateX(12deg) rotateY(12deg);
}

/* 左侧（cell-4）触发：向左翻转 */
.trigger-grid:has(.cell-4:hover) ~ .card-body {
  transform: rotateX(0deg) rotateY(-12deg);
}

/* 右下角（cell-9）触发：向右下方俯下 */
.trigger-grid:has(.cell-9:hover) ~ .card-body {
  transform: rotateX(-12deg) rotateY(12deg);
}
```

---

## 三、优缺点权衡（Trade-offs）
- **优势**：纯声明式 CSS，渲染极为跟手顺滑，零 JS 内存泄漏；
- **局限**：网格划分越密（如 $5 	imes 5$），CSS 规则条目越多；对于超平滑无级连续跟随，JS 依然是更适合的工具；但对于常规卡片 3D 浮动，9 宫格方案具备极高的实用价值。