# CSS 超真实拟态连接按钮（Connect Button）

> **视频来源**：[【【CSS】教你做一个超真实的拟态连接按钮】](https://www.bilibili.com/video/BV1SL7G6aE3u)  
> **作者**：元自软汤  
> **源码仓库**：[Gitee / yzrt](https://gitee.com/greyd097/yzrt) | 设计参考 Pinterest  
> **核心标签**：`拟态设计` `CSS阴影层次` `连接按钮` `Micro-interactions`

---

## 效果预览与设计亮点

![拟态连接按钮总览](./assets/button_overview.jpg)

本案例演示了一个兼具复古硬件手感与未来科技质感的电源/连接切换按钮（Connect Toggle）。

### 核心亮点
1. **仅 200 行纯 CSS**：零复杂依赖，纯原生样式打造顶级物理立体感；
2. **6 层复合阴影构建凹陷底座**：
   - 4 层内阴影（`inset`）精雕外圈凹坑与接缝；
   - 2 层外阴影塑造浮凸台阶；
3. **按压反馈动效**：
   - 按下时按钮几何比例微缩（`scale(0.96)`），阴影收窄加深；
   - 状态指示灯通过 `filter: grayscale()` 与发光阴影实现秒级通断；
4. **文字渐变波浪动效**：按钮下方文字带有流动光影波浪。

---

## 一、阴影层叠艺术（核心参数解析）

![阴影层次结构拆解](./assets/shadow_layers.jpg)

视频强调：**逼真的凹凸物理感源于“多重硬阴影 + 柔和暗影”的混合。**

```css
/* 底层凹槽底座 */
.button-base {
  background: linear-gradient(145deg, #2b2e38, #20232a);
  border-radius: 50%;
  box-shadow: 
    /* 4 层内阴影刻画深坑与侧向受光 */
    inset 0 8px 12px rgba(0, 0, 0, 0.7),
    inset 0 -8px 12px rgba(255, 255, 255, 0.08),
    inset 4px 0 8px rgba(0, 0, 0, 0.5),
    inset -4px 0 8px rgba(0, 0, 0, 0.5),
    /* 2 层外阴影形成台阶落差 */
    0 12px 24px rgba(0, 0, 0, 0.6),
    0 4px 8px rgba(0, 0, 0, 0.4);
}

/* 缝隙隔离层（让按钮和底盘产生物理断开感） */
.seam-gap {
  border: 1px solid rgba(0, 0, 0, 0.8);
  box-shadow: 0 1px 1px rgba(255, 255, 255, 0.1);
}
```

---

## 二、按压与激活交互设计

![激活与状态切换](./assets/connect_active.jpg)

### 1. 按压状态（`:active`）
```css
.connect-btn:active {
  transform: scale(0.97);
  box-shadow: 
    inset 0 4px 8px rgba(0, 0, 0, 0.8),
    0 2px 4px rgba(0, 0, 0, 0.4);
}
```

### 2. 状态灯通断与滤镜联动
无需频繁切换 class 或改变复杂背景，作者采用灰度滤镜技巧：
```css
/* 默认未连接态：置灰指示灯与文字 */
.status-light {
  background: #00ffaa;
  box-shadow: 0 0 12px #00ffaa, 0 0 24px #00ffaa;
  filter: grayscale(1) opacity(0.3);
  transition: filter 0.4s cubic-bezier(0.4, 0, 0.2, 1);
}

/* 激活已连接态：恢复完整发光 */
.connected .status-light {
  filter: grayscale(0) opacity(1);
}
```

---

## 三、时间轴与核心思路索引
- `[00:00]` 仅需 200 余行代码，还原高级硬件质感连接按钮
- `[00:06]` **阴影体系**：4 层内阴影 + 2 层外阴影构建基础底座
- `[00:11]` **缝隙层**：中间缝隙单独成层，加深凹陷真实度
- `[00:20]` **按键主体**：顶部纯色，覆盖圆形渐变阴影遮罩
- `[00:27]` **按压与滤镜**：按下时体块缩小，指示灯利用灰度滤镜实现即时开关切换