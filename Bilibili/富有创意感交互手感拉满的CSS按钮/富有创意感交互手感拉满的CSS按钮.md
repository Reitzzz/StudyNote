# 富有创意感、交互手感拉满的 CSS 按钮

> **视频来源**：[【一个富有创意感，交互手感拉满的CSS按钮】](https://www.bilibili.com/video/BV1UnwQzmENn)  
> **作者**：元自软汤  
> **原作者**：dexter-st on [uiverse.io](https://uiverse.io/dexter-st/itchy-wolverine-84)  
> **核心标签**：`交互动效` `微交互` `SVG边角` `弹性贝塞尔` `CSS变量`

---

## 效果预览与设计亮点

![按钮动效与整体手感](./assets/btn_handfeel_overview.jpg)

这是一个极具视觉冲击力的黑金微交互按钮：悬停时，四个边角 SVG 弧线动态延展，上下两组隐藏标签带着回弹动画滑出，整体伴随色相流转与阴影爆发。

### 核心亮点
1. **结构精巧**：外层容器 + 上下滑出标签 + 4 个精细定位的角部 SVG 弧线；
2. **CSS 变量集中控制**：阴影偏移 `--offset` 与过度时长 `--duration` 采用变量联动计算；
3. **超调回弹贝塞尔曲线**：Y 坐标超越 1.0 的贝塞尔参数，实现物理弹性回弹；
4. **色相旋转滤镜**：移入时自动利用 `filter: hue-rotate()` 产生流光色彩变幻。

---

## 一、DOM 结构组成

```html
<button class="cool-btn">
  <!-- 1. 移入时向上滑出的装饰标签 -->
  <span class="tag tag-top">FEATURED</span>

  <!-- 2. 主体文案 -->
  <span class="btn-content">GET STARTED</span>

  <!-- 3. 移入时向下滑出的辅助标签 -->
  <span class="tag tag-bottom">EXPLORE NOW</span>

  <!-- 4. 四个角部的装饰 SVG 弧线 -->
  <svg class="corner top-left" viewBox="0 0 20 20">...</svg>
  <svg class="corner top-right" viewBox="0 0 20 20">...</svg>
  <svg class="corner bottom-left" viewBox="0 0 20 20">...</svg>
  <svg class="corner bottom-right" viewBox="0 0 20 20">...</svg>
</button>
```

---

## 二、角部 SVG 与两层 Drop Shadow

![SVG角标与阴影](./assets/svg_corners.jpg)

按钮四角的几何弧线并非图片，而是内嵌矢量 SVG：
```css
.cool-btn .corner {
  position: absolute;
  width: 14px;
  height: 14px;
  fill: none;
  stroke: var(--accent-color, #ffd700);
  stroke-width: 2;
  /* 两层 Drop Shadow 产生辉光与立体感 */
  filter: 
    drop-shadow(0 0 4px var(--accent-color, #ffd700))
    drop-shadow(0 0 10px rgba(255, 215, 0, 0.5));
  transition: transform var(--duration, 0.4s) var(--elastic-curve);
}

/* 悬停时四角向外弹性展开 */
.cool-btn:hover .top-left     { transform: translate(-3px, -3px); }
.cool-btn:hover .top-right    { transform: translate(3px, -3px); }
.cool-btn:hover .bottom-left  { transform: translate(-3px, 3px); }
.cool-btn:hover .bottom-right { transform: translate(3px, 3px); }
```

---

## 三、弹性回弹贝塞尔曲线（关键参数）

![回弹动画参数解析](./assets/elastic_bezier.jpg)

为了让标签弹出与微缩具备如同真实弹簧的手感，作者在 `transition` 中使用了一个**超出 1.0** 的贝塞尔曲线：
```css
:root {
  /* 关键：第 4 个参数为 1.25，发生超调回弹 */
  --elastic-curve: cubic-bezier(0.34, 1.25, 0.64, 1);
  --duration: 0.45s;
}

.cool-btn .tag {
  opacity: 0;
  transition: 
    transform var(--duration) var(--elastic-curve),
    opacity var(--duration) ease;
}

.cool-btn:hover .tag-top {
  opacity: 1;
  transform: translateY(-24px) scale(0.9);
}

.cool-btn:hover .tag-bottom {
  opacity: 1;
  transform: translateY(24px) scale(0.9);
}
```