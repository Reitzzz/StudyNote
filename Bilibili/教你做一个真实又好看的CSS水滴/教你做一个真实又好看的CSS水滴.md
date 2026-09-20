# 教你做一个真实又好看的 CSS 水滴

> **视频来源**：[【教你做一个真实又好看的CSS水滴】](https://www.bilibili.com/video/BV1tPQFB3E44)  
> **作者**：元自软汤  
> **源码仓库**：[Gitee / yzrt](https://gitee.com/greyd097/yzrt)  
> **核心标签**：`CSS水滴` `8参数圆角` `复合阴影` `透明高光`

---

## 效果预览与设计亮点

![水滴效果总览](./assets/water_drop_overview.jpg)

本案例通过纯 CSS 还原了表面张力作用下的有机不规则液滴质感，晶莹剔透且支持动态有机律动。

### 核心亮点
1. **8 参数不规则圆角（Fancy Border-Radius）**：打破传统单一半径的几何圆，生成拟真有机水滴轮廓；
2. **三层复合阴影（两内一外）**：
   - 浅色内阴影勾勒迎光面透光边缘；
   - 深色内阴影表现背水面折射暗区；
   - 柔和外阴影表现水滴投射在承载物上的物理接触阴影；
3. **非对称双高光点**：绝对定位在阴影深色侧上方，形成光学聚焦质感；
4. **零开销变形**：直接对宽高或圆角应用 CSS 关键帧动画，即可模拟液滴流动。

---

## 一、8 参数圆角构建水滴轮廓

![8参数圆角原理](./assets/border_radius_8.jpg)

CSS 的 `border-radius` 支持通过 `/` 分隔分别定义 4 个角的**水平半径**与**垂直半径**：
```css
.water-drop {
  width: 150px;
  height: 150px;
  /* 8 个独立半径参数：水平 4 角 / 垂直 4 角 */
  border-radius: 68% 32% 43% 57% / 43% 38% 62% 57%;
  background: transparent;
  position: relative;
}
```

---

## 二、三层阴影与透光质感

```css
.water-drop {
  box-shadow: 
    /* 1. 外阴影：水滴在桌面上的软接触阴影 */
    10px 10px 15px rgba(0, 0, 0, 0.15),
    /* 2. 深色内阴影：左上侧边缘聚集的折射暗区 */
    inset 10px 10px 15px rgba(0, 0, 0, 0.1),
    /* 3. 浅色内阴影：右下侧透光的发白透光区 */
    inset -10px -10px 15px rgba(255, 255, 255, 0.8);
}
```

---

## 三、高光点与动态流动

![高光定位与形变](./assets/droplet_highlight.jpg)

利用伪元素 `::before` 与 `::after` 制作水滴上方的反光焦点：
```css
/* 主高光 */
.water-drop::before {
  content: "";
  position: absolute;
  top: 25px;
  left: 30px;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #fff;
  opacity: 0.9;
}

/* 次级弱高光 */
.water-drop::after {
  content: "";
  position: absolute;
  top: 55px;
  left: 25px;
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: #fff;
  opacity: 0.6;
}

/* 动态律动变形动画 */
@keyframes morph {
  0%, 100% {
    border-radius: 68% 32% 43% 57% / 43% 38% 62% 57%;
  }
  50% {
    border-radius: 45% 55% 60% 40% / 55% 45% 50% 50%;
  }
}

.water-drop.animated {
  animation: morph 4s infinite ease-in-out;
}
```