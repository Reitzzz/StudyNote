# 纯 CSS 高仿苹果液态玻璃（Liquid Glass）

> **视频来源**：[【纯CSS高仿苹果液态玻璃（liquid glass），你觉得怎么样？】](https://www.bilibili.com/video/BV1J8QSBqEpy)  
> **作者**：元自软汤  
> **源码仓库**：[Gitee / yzrt](https://gitee.com/greyd097/yzrt/tree/master/)  
> **核心标签**：`Apple液态玻璃` `Liquid Glass` `拟态磨砂` `双层边框` `高光反射`

---

## 效果预览与设计亮点

![苹果液态玻璃效果总览](./assets/liquid_glass_overview.jpg)

苹果 iOS / macOS 系统中的磨砂与液态玻璃（Liquid Glass）折射一直是以 WebGL 或 Shader 实现的难点。本视频在不用笨重 WebGL 和卡顿 SVG 滤镜的前提下，用纯 CSS 在拟真度与轻量级之间找到了极佳的平衡点。

### 核心亮点
1. **多重内阴影层次延展**：
   - 黑色深阴影作为底层暗区；
   - 两层半透明白色边缘光叠在黑色阴影之上，衔接自然渐变；
2. **物理双层线边框**：利用伪元素或双重边框创造光学透镜边缘折射感；
3. **高通透滤镜组合**：结合 `backdrop-filter: blur(...)` 与容器级 `contrast()` 滤镜，凸显玻璃通透度。

---

## 一、内阴影与边缘高光代码

![内阴影与多重高光](./assets/inner_shadow_layers.jpg)

```css
.liquid-glass {
  position: relative;
  width: 320px;
  height: 200px;
  border-radius: 28px;
  
  /* 基础磨砂模糊 */
  background: rgba(255, 255, 255, 0.12);
  backdrop-filter: blur(25px) saturate(180%);
  -webkit-backdrop-filter: blur(25px) saturate(180%);

  /* 核心：四重复合阴影体系 */
  box-shadow:
    /* 1. 顶部白边缘高光 */
    inset 0 1px 1px 0 rgba(255, 255, 255, 0.8),
    /* 2. 内部漫反射浅白体亮 */
    inset 0 0 20px 2px rgba(255, 255, 255, 0.2),
    /* 3. 底部与侧向折射暗区 */
    inset 0 -10px 20px 0 rgba(0, 0, 0, 0.25),
    /* 4. 浅色背景下的外层微弱清晰阴影 */
    0 10px 30px rgba(0, 0, 0, 0.12);
}
```

---

## 二、双层线边框与透镜折射模拟

![双层边框与图标滤镜](./assets/glass_specular.jpg)

为了模拟玻璃边缘的透镜折射厚度：
```css
.liquid-glass::before {
  content: "";
  position: absolute;
  inset: -1px;
  border-radius: inherit;
  padding: 1px;
  /* 双渐变描边：上亮下暗 */
  background: linear-gradient(135deg, rgba(255, 255, 255, 0.6), rgba(255, 255, 255, 0.05) 50%, rgba(0, 0, 0, 0.3));
  -webkit-mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
  -webkit-mask-composite: xor;
  mask-composite: exclude;
  pointer-events: none;
}

/* 内部图标与文字的阴影 */
.liquid-glass .icon {
  filter: drop-shadow(0 4px 8px rgba(0, 0, 0, 0.3));
}
```

---

## 三、评论区技术探讨
- 评论区指出：苹果官方的 Vibrancy 是系统级底层混合管线，而 Web 纯 CSS 方案通过“高斯模糊 + 对比度强化 + 双层定向高光”，已经足以在 95% 的业务界面中平替系统级毛玻璃，性能开销极低。