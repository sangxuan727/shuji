# Brew & Bean 咖啡店

一个使用玻璃拟态 (Glassmorphism) 风格设计的现代咖啡店菜单网站。

![License](https://img.shields.io/badge/license-MIT-blue.svg)

## 特性

- 🎨 玻璃拟态设计风格
- 📱 响应式布局，适配各种设备
- 🎭 菜单分类筛选功能
- 🛒 购物车添加功能
- ✨ 流畅的动画效果
- 🌙 深色主题背景

## 技术栈

- HTML5
- CSS3 (Glassmorphism, Animations)
- JavaScript (ES6+)
- Google Fonts (Poppins)

## 功能展示

### 菜单筛选
- 全部
- 咖啡
- 茶饮
- 甜点

### 交互效果
- 卡片悬停动画
- 添加到购物车提示
- 平滑滚动导航
- 导航栏滚动效果

## 预览

直接在浏览器中打开 `index.html` 文件即可预览。

## 安装

```bash
# 克隆仓库
git clone https://github.com/your-username/brew-and-bean.git

# 进入项目目录
cd brew-and-bean

# 用浏览器打开
open index.html
```

## 项目结构

```
brew-and-bean/
├── index.html      # 主页面
├── style.css       # 样式文件
├── script.js       # JavaScript 功能
└── README.md       # 项目说明
```

## 自定义

### 修改颜色主题

在 `style.css` 中修改 CSS 变量：

```css
:root {
    --primary-color: #667eea;
    --secondary-color: #764ba2;
    --accent-color: #f093fb;
}
```

### 添加新菜单项

在 `index.html` 的 `.menu-grid` 中添加新的菜单卡片：

```html
<div class="menu-item glass-card" data-category="coffee">
    <div class="item-image">☕</div>
    <h3>新饮品</h3>
    <p>饮品描述</p>
    <div class="item-footer">
        <span class="price">¥XX</span>
        <button class="add-to-cart">+</button>
    </div>
</div>
```

## 浏览器支持

- Chrome (最新版)
- Firefox (最新版)
- Safari (最新版)
- Edge (最新版)

## 许可证

MIT License - 详见 [LICENSE](LICENSE) 文件

## 作者

**Brew & Bean Team**

---

如果这个项目对您有帮助，请给个 ⭐ 支持一下！
