# 一个案例教你做 CSS 长动画（纸飞机提交按钮）

> **视频来源**：[【一个案例教你做CSS长动画】](https://www.bilibili.com/video/BV1cpPWzhEnh)  
> **作者**：元自软汤  
> **原作者**：Lakshay-art on [uiverse.io](https://uiverse.io/Lakshay-art/polite-tiger-43)  
> **核心标签**：`CSS长动画` `Keyframes编排` `纸飞机动画` `状态流转`

---

## 效果预览与设计亮点

![长动画按钮总览](./assets/long_anim_overview.jpg)

本案例以经典的“纸飞机发送并转化为成功对勾（Paper Plane Submit）”为例，系统拆解了复杂多阶段 CSS 连续动画的解构思路。

### 核心亮点
1. **分阶段时序思维（Phase-based Keyframing）**：将复杂连续动画拆解为阶段一（发射与升空）与阶段二（落地与收拢）；
2. **多零件时间轴对齐**：图标、按钮外壳、文字、勾选标记各自通过独立动画关键帧在同一时间轴上精密咬合；
3. **纯 CSS 触发**：点击后触发整套约 2~3 秒的长序列动画，无需繁重的 JS 动画引擎。

---

## 一、两大动画阶段拆解

![阶段一发射与抖动](./assets/stage1_flight.jpg)

### 阶段一：发射起飞（0% ~ 50%）
1. **纸飞机图标**：旋转角度并向右上方向平移，模拟起跑加速；
2. **尾焰与气流**：透明度由 0 变为 1 并后向偏移；
3. **按钮底座**：先向下微弹抖动蓄力（反向预备动作），随后整体向上微浮。

---

## 二、第二阶段：落地与成功状态（50% ~ 100%）

![阶段二成功对勾](./assets/stage2_success.jpg)

1. **旧文本（"Submit"）**：向上淡出并缩小消失；
2. **新文本（"Sent!"）**：从下方升起淡入；
3. **完成图标（绿色对勾 Checkmark）**：从左侧划入，伴随弹性微缩完成定格。

```css
/* 纸飞机飞行关键帧 */
@keyframes planeFly {
  0% {
    transform: translate(0, 0) rotate(0deg);
  }
  20% {
    transform: translate(-4px, 2px) rotate(-10deg);
  }
  40% {
    transform: translate(20px, -20px) rotate(25deg);
    opacity: 1;
  }
  50% {
    transform: translate(80px, -60px) rotate(45deg);
    opacity: 0;
  }
  /* 阶段二：重置并在右侧作为对勾或隐藏 */
  100% {
    transform: translate(0, 0);
    opacity: 0;
  }
}

/* 按钮底盘蓄力下沉与恢复 */
@keyframes buttonBounce {
  0%, 100% { transform: scale(1); }
  25% { transform: scale(0.95, 0.92); } /* 压扁蓄力 */
  50% { transform: scale(1.02, 1.05); } /* 释放回弹 */
}
```

---

## 三、核心经验
- 长动画的关键不是一气呵成，而是**理清零件布局 + 定好各阶段百分比切点**，剩下的就是对每一帧微调补间参数。