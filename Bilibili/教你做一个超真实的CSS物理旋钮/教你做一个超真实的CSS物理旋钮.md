# 教你做一个超真实的 CSS 物理旋钮（400mAh 档位调节器）

> **视频来源**：[【教你做一个超真实的CSS物理旋钮】](https://www.bilibili.com/video/BV17aZuBvE6L)  
> **作者**：元自软汤  
> **原作者**：Pradeepsaranbishnoi on [uiverse.io](https://uiverse.io/Pradeepsaranbishnoi/hungry-bat-66)  
> **核心标签**：`物理旋钮` `CSS状态机` `单选伪类` `兄弟选择器` `拟物阴影`

---

## 效果预览与设计亮点

![物理旋钮外观与档位总览](./assets/physical_knob_overview.jpg)

这是一个极具工业设计质感的复古物理刻度旋钮（带有 0、1、2、3、4、5 档位调节与发光指针指示）。

### 核心亮点
1. **纯 CSS 驱动的完整状态机**：利用 `<input type="radio">` 配合兄弟选择器 `~`，彻底免除 JS 逻辑；
2. **金属刻度盘与光泽倒角**：
   - 最外层透明圆环仅靠外阴影勾勒边框；
   - 内部深色圆盘配合细致内阴影与渐变模拟磨砂深凹金属；
   - 三条带浅色边框的直线模拟刻痕裂缝；
3. **同心圆叠压形成旋钮阶梯**：3 个同心圆各自配置不同内/外阴影叠加出梯田状旋钮体积；
4. **凹陷小指针与模糊发光圈**。

---

## 一、分层结构拆解

![旋钮同心圆与指针结构](./assets/knob_layers.jpg)

```html
<!-- 隐藏的单选状态组 -->
<input type="radio" name="knob" id="lvl-0" checked hidden>
<input type="radio" name="knob" id="lvl-1" hidden>
<input type="radio" name="knob" id="lvl-2" hidden>
<input type="radio" name="knob" id="lvl-3" hidden>

<!-- 物理旋钮主体 -->
<div class="knob-shell">
  <!-- 刻度触发区域集合（与指针同一层级） -->
  <div class="dial-marks">
    <label for="lvl-0" class="mark mark-0">0</label>
    <label for="lvl-1" class="mark mark-1">1</label>
    <label for="lvl-2" class="mark mark-2">2</label>
    <label for="lvl-3" class="mark mark-3">3</label>

    <!-- 旋转指针（凹点 + 发光圈） -->
    <div class="knob-indicator">
      <div class="dot"></div>
      <div class="glow"></div>
    </div>
  </div>

  <!-- 中心立体旋钮阶梯 -->
  <div class="knob-core">
    <div class="layer layer-1"></div>
    <div class="layer layer-2"></div>
    <div class="layer layer-3"></div>
  </div>
</div>
```

---

## 二、CSS 状态机实现（核心选择器）

![CSS Radio状态机联动](./assets/radio_state_machine.jpg)

视频强调：**因为数字点击区（Label）和旋转指针处于同一父级下，通过 `~` 兄弟选择器即可直接控制指针的旋转角。**

```css
/* 基础指针过渡 */
.knob-indicator {
  transition: transform 0.4s cubic-bezier(0.34, 1.25, 0.64, 1);
}

/* 档位 0：旋转至起始角 */
#lvl-0:checked ~ .knob-shell .knob-indicator {
  transform: rotate(0deg);
}

/* 档位 1：顺时针偏转 45度 */
#lvl-1:checked ~ .knob-shell .knob-indicator {
  transform: rotate(45deg);
}

/* 档位 2：顺时针偏转 90度 */
#lvl-2:checked ~ .knob-shell .knob-indicator {
  transform: rotate(90deg);
}

/* 档位 3：顺时针偏转 135度 */
#lvl-3:checked ~ .knob-shell .knob-indicator {
  transform: rotate(135deg);
}

/* 对应档位数字高亮 */
#lvl-1:checked ~ .knob-shell .mark-1,
#lvl-2:checked ~ .knob-shell .mark-2,
#lvl-3:checked ~ .knob-shell .mark-3 {
  color: #00ffaa;
  text-shadow: 0 0 8px #00ffaa;
}
```

---

## 三、结语金句
- *“优秀的布局结构，是顺利描绘样式的基石；惊喜的参数调和，是填充质感的细节；而先预见它最终的样子，才是完成它的起点。”*