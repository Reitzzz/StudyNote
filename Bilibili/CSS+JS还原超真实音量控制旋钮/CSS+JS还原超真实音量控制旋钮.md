# CSS+JS 还原超真实音量控制旋钮

> **视频来源**：[【CSS+JS，还原超真实音量控制旋钮】](https://www.bilibili.com/video/BV1YN8R6pEND)  
> **作者**：元自软汤  
> **开源工程**：[腾讯文档开源表](https://docs.qq.com/sheet/DRnZhbUtJUUZDSVVY?tab=BB08J2) | 设计参考 Pinterest  
> **核心标签**：`拟物化设计` `Skeuomorphism` `音量旋钮` `CSS环形布局` `角度计算`

---

## 效果预览与设计亮点

![旋钮外观与指示灯总览](./assets/knob_overview.jpg)

本案例复刻了一个高保真、硬件级质感的音量控制旋钮（Volume Knob），带有环形 LED 点阵指示灯与平滑拖拽阻尼感。

### 核心亮点
1. **纯 CSS 雕刻真实金属质感**：不到 200 行代码，无需 3D 渲染库或复杂贴图；
2. **多层复合阴影与渐变**：
   - 底部采用模糊渐变圆塑造背景凹凸深度；
   - 4 个同心圆层叠，以多层内阴影（`inset`）刻画边缘厚度，外阴影构建浮起体积感；
3. **环形点阵参数化布局**：使用 CSS 变量 `--angle` 统一计算每个指示灯容器的旋转角；
4. **简洁健壮的 JS 角度换算**：将鼠标垂直位移（`deltaY`）映射为 `[0, 1]` 归一化比例，实时驱动旋钮角度与点亮指示灯数量。

---

## 一、HTML 结构拆解

旋钮的 DOM 层次清晰分为：背景凹槽层、环形指示灯阵列、中心金属旋钮。

```html
<div class="knob-container">
  <!-- 1. 背景渐变与环形灯轨道 -->
  <div class="knob-base"></div>

  <!-- 2. 环形刻度指示灯集合 -->
  <div class="led-ring">
    <!-- 每个指示灯包裹在长方形容器内，通过 CSS 变量定位角度 -->
    <div class="led-bar" style="--i: 0;"><i></i></div>
    <div class="led-bar" style="--i: 1;"><i></i></div>
    <div class="led-bar" style="--i: 2;"><i></i></div>
    <!-- ... 共 N 个刻度 -->
  </div>

  <!-- 3. 中心旋转旋钮主体 -->
  <div class="knob-dial" id="dial">
    <!-- 凹陷小指示点与聚光圈 -->
    <div class="dial-indicator"></div>
  </div>
</div>
```

---

## 二、CSS 质感与环形布局原理

![旋钮层次与环形布局拆解](./assets/knob_structure.jpg)

### 1. 旋钮主体的“体积感”与“厚度感”
- **两层外阴影（Drop Shadow）**：
  ```css
  box-shadow: 
    0 15px 25px rgba(0, 0, 0, 0.4),
    0 5px 10px rgba(0, 0, 0, 0.2);
  ```
  产生旋钮高出底座表面的物理投影。
- **两层内阴影（Inset Shadow）**：
  ```css
  box-shadow: 
    inset 0 2px 3px rgba(255, 255, 255, 0.6),
    inset 0 -3px 5px rgba(0, 0, 0, 0.5);
  ```
  在旋钮圆盘边缘制造顶面受光高光（上白）与背光暗面（下黑），凸显倒角金属厚度。

### 2. 环形 LED 指示灯的巧妙排布
视频讲解的关键技巧：**不要直接计算三角函数 $(x, y)$ 坐标**，而是将每个光点放在一个高度为旋钮直径的细长矩形容器顶部：
```css
.led-bar {
  position: absolute;
  top: 50%;
  left: 50%;
  width: 2px;
  height: 100%; /* 贯穿底盘直径 */
  transform: translate(-50%, -50%) rotate(calc(var(--i) * var(--step-angle)));
  pointer-events: none;
}

.led-bar i {
  display: block;
  width: 4px;
  height: 4px;
  border-radius: 50%;
  background: #333; /* 未激活暗色 */
  transition: background 0.15s, box-shadow 0.15s;
}

/* 激活发光状态 */
.led-bar.active i {
  background: #00e5ff;
  box-shadow: 0 0 8px #00e5ff, 0 0 12px #00e5ff;
}
```

---

## 三、JS 交互与数学映射逻辑

![JS 角度计算与映射回路](./assets/js_angle_calc.jpg)

视频中详细讲解了拖拽时 Y 轴位移向角度的换算公式：

```javascript
const dial = document.getElementById("dial");
const leds = document.querySelectorAll(".led-bar");

let isDragging = false;
let startY = 0;
let currentAngle = 0; // 当前角度（如 -135deg ~ 135deg，总跨度 270deg）

const MIN_ANGLE = -135;
const MAX_ANGLE = 135;
const TOTAL_ANGLE = MAX_ANGLE - MIN_ANGLE; // 270度
const TOTAL_LEDS = leds.length;

window.addEventListener("mousedown", (e) => {
  if (e.target.closest(".knob-dial")) {
    isDragging = true;
    startY = e.clientY;
  }
});

window.addEventListener("mousemove", (e) => {
  if (!isDragging) return;

  // 1. 计算 Y 轴差值（向上滑动为正）
  const deltaY = startY - e.clientY;
  
  // 2. 映射为旋转角增量（配合灵敏度系数）
  let targetAngle = currentAngle + deltaY * 1.5;
  targetAngle = Math.max(MIN_ANGLE, Math.min(MAX_ANGLE, targetAngle));

  // 3. 驱动旋钮 CSS 旋转
  dial.style.transform = `rotate(${targetAngle}deg)`;

  // 4. 归一化为 [0, 1] 比例
  const progress = (targetAngle - MIN_ANGLE) / TOTAL_ANGLE;

  // 5. 计算当前点亮指示灯数量
  const activeCount = Math.round(progress * TOTAL_LEDS);
  leds.forEach((led, idx) => {
    led.classList.toggle("active", idx < activeCount);
  });
});

window.addEventListener("mouseup", () => {
  isDragging = false;
});
```

---

## 四、评论区与经验总结
- 拟物态（Neumorphism / Skeuomorphism）重新流行，核心是用细腻的阴影和内发光模拟物理世界的触感；
- 避免复杂的 Canvas / WebGL，纯 DOM + CSS 能够实现极致流畅的 60FPS 硬件加速，且自适应性极佳。