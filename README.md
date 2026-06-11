# NCT WISH Official Fan Site 🌟

一个为NCT WISH粉丝打造的精美网站,展示6位成员的详细信息、舞台视频、周边商品和粉丝互动内容。

**🌐 在线访问**: [https://smtr25.github.io/WISH/index.html](https://smtr25.github.io/WISH/index.html)

![NCT WISH](images/wish.jpg)

## ✨ 功能特性

- **成员介绍**: 详细展示SION、RIKU、YUSHI、JAEHEE、RYO、SAKUYA 6位成员的个人资料、TMI趣事和推荐视频
- **团体轮播**: 精美的照片轮播展示,包含团体照和成员个人照
- **舞台欣赏**: 收录精彩舞台表演视频
- **MV作品**: 官方音乐视频合集
- **安利视频**: 粉丝推荐的优质视频内容
- **留言板**: 粉丝互动交流空间
- **响应式设计**: 完美适配手机、平板和桌面设备
- **手绘装饰**: 独特的拼贴风格视觉设计

## 🎨 技术栈

- **HTML5** - 页面结构
- **CSS3** - 样式设计(渐变、动画、Flexbox布局)
- **JavaScript (ES6+)** - 交互逻辑和数据管理
- **Bilibili API** - 视频数据获取

## 📁 项目结构

```
WISH/
├── index.html          # 首页(包含所有模块)
├── members.html        # 成员介绍页
├── merchandise.html    # 周边商品页
├── stage.html          # 舞台欣赏页
├── mv.html             # MV作品页
├── fanvideos.html      # 安利视频页
├── messages.html       # 留言板页
├── style.css           # 样式文件
├── main.js             # JavaScript逻辑和数据
├── images/             # 图片资源
│   ├── sion.jpg        # 成员照片
│   ├── riku.jpg
│   ├── yushi.jpg
│   ├── jaehee.jpg
│   ├── ryo.jpg
│   ├── sakuya.jpg
│   └── ...             # 其他装饰图片和团体照
└── videos/             # 视频资源
    └── stage-performance.mp4
```

## 🚀 快速开始

### 方式1: 直接访问在线网站(推荐)

直接在浏览器中打开: **https://smtr25.github.io/WISH/index.html**

无需安装任何软件,随时随地可以访问!

**多页面导航:**
- [首页](https://smtr25.github.io/WISH/index.html) - 完整展示所有内容
- [成员介绍](https://smtr25.github.io/WISH/members.html) - 6位成员详细资料
- [周边商品](https://smtr25.github.io/WISH/merchandise.html) - 官方周边展示
- [舞台欣赏](https://smtr25.github.io/WISH/stage.html) - 精彩舞台表演
- [MV作品](https://smtr25.github.io/WISH/mv.html) - 音乐视频合集
- [安利视频](https://smtr25.github.io/WISH/fanvideos.html) - 粉丝推荐内容
- [留言板](https://smtr25.github.io/WISH/messages.html) - 粉丝互动交流

### 方式2: 本地运行

### 本地运行

1. **克隆仓库**
```bash
git clone https://github.com/SMTR25/WISH.git
cd WISH
```

2. **直接在浏览器中打开**
```bash
# Windows
start index.html

# Mac
open index.html

# Linux
xdg-open index.html
```

3. **或使用本地服务器**
```bash
# Python 3
python -m http.server 8080

# Node.js (需要先安装 http-server)
npx http-server -p 8080
```

然后访问 `http://localhost:8080`

### GitHub Pages 部署

本项目已配置GitHub Pages自动部署:

1. 推送代码到main分支
```bash
git add .
git commit -m "更新说明"
git push origin main
```

2. 等待1-3分钟,访问 `https://smtr25.github.io/WISH/`

## 👥 成员介绍

| 成员 | 生日 | 家乡 | 担当 | 主题色 |
|------|------|------|------|--------|
| **SION** (吴是温) | 2002.05.11 | 韩国木浦 | 队长 | 💜 淡紫色 |
| **RIKU** (前田陆) | 2003.06.28 | 日本福井 | 主Rapper | ❤️ 淡红色 |
| **YUSHI** (得能勇志) | 2004.04.05 | 日本东京 | 主Vocal | 💙 淡蓝色 |
| **JAEHEE** (金栽禧) | 2005.09.02 | 韩国首尔 | Vocal | 💚 淡绿色 |
| **RYO** (广濑辽) | 2007.08.04 | 日本大阪 | Vocal | 💛 淡黄色 |
| **SAKUYA** (藤永咲哉) | 2008.05.14 | 日本东京 | Maknae | 🤍 米白色 |

## 🎯 主要功能模块

### 1. 首页横幅
- 拼贴风格背景装饰
- 团队统计数据展示
- 平滑滚动导航

### 2. 成员卡片
- 个性化主题色
- TMI趣闻信息框
- 推荐视频链接
- 渐变过渡效果

### 3. 照片轮播
- 多组照片分类展示(blue/green/pink/white系列)
- 左右切换按钮
- 指示器导航
- 自动播放功能

### 4. 视频区域
- Bilibili视频嵌入
- 舞台表演视频
- MV作品展示
- 粉丝安利视频

### 5. 留言板
- 粉丝留言提交
- 实时显示留言列表
- 本地存储支持

## 🎨 设计特色

- **柔和渐变背景**: 使用淡雅的蓝粉渐变营造梦幻氛围
- **手绘装饰元素**: 拼贴风格的图片装饰增添趣味性
- **圆角卡片设计**: 20px圆角打造现代感UI
- **毛玻璃效果**: backdrop-filter实现优雅的半透明效果
- **流畅动画**: CSS transition和transform提供顺滑交互体验

## 📱 响应式支持

- ✅ 桌面端 (≥1200px)
- ✅ 平板端 (768px - 1199px)
- ✅ 手机端 (<768px)

##  开发说明

### 多页面架构

本项目采用**多页面应用(MPA)**架构,每个功能模块对应独立HTML文件:

- **index.html**: 首页,包含所有模块的完整展示
- **members.html**: 仅显示成员介绍模块
- **merchandise.html**: 仅显示周边商品模块
- **stage.html**: 仅显示舞台欣赏模块
- **mv.html**: 仅显示MV作品模块
- **fanvideos.html**: 仅显示安利视频模块
- **messages.html**: 仅显示留言板模块

所有页面共享同一个`style.css`和`main.js`,通过JavaScript动态检测当前页面并渲染对应内容。

### 修改成员数据

在 `main.js` 中编辑 `membersData` 数组:

```javascript
{
    id: 1,
    name: "SION",
    birthday: "2002.05.11",
    position: "队长",
    themeColor: "#E6D7FF",
    tmi: "趣事内容...",
    // ...
}
```

### 添加轮播照片

在 `main.js` 中编辑 `groupPhotosData` 对象:

```javascript
const groupPhotosData = {
    blue: [
        { id: 1, title: "WHITE", image: "images/white.jpg", caption: "描述" },
        // 更多照片...
    ],
    // 其他系列...
};
```

### 添加新页面

如需添加新页面(例如投票、测试等):

1. **创建HTML文件**(如 `voting.html`):
```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <title>投票 - NCT WISH</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <nav class="navbar">...</nav>
    
    <section id="voting" class="page-content">
        <!-- 你的内容 -->
    </section>
    
    <footer class="footer">...</footer>
    <script src="main.js"></script>
</body>
</html>
```

2. **在所有页面的导航栏中添加链接**
3. **在main.js的DOMContentLoaded中添加渲染逻辑**

### 调整样式

在 `style.css` 中修改对应的CSS类:

```css
.member-card {
    border-radius: 20px; /* 调整圆角 */
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.05); /* 调整阴影 */
}
```

## 🌐 浏览器兼容性

- Chrome (推荐) ✅
- Firefox ✅
- Safari ✅
- Edge ✅
- Opera ✅

##  更新日志

### 2024 - 最新版本
- ✅ **多页面架构重构** - 将单页应用拆分为7个独立页面
- ✅ 添加6位成员完整资料(TMI趣闻、主题色、推荐视频)
- ✅ 实现照片轮播功能(15张照片,4个系列)
- ✅ 集成Bilibili视频API
- ✅ 优化移动端适配(响应式设计)
- ✅ 添加WISH概念介绍模块
- ✅ 删除未使用的字体和测试文件
- ✅ 添加meta description和favicon
- ✅ JavaScript动态页面检测和内容渲染
- ✅ 完善项目文档和README

---

**Made with 💖 by NCTzen**

*WISH FOR OUR WISH* 🌟

---

## 🔗 联系方式

- **GitHub**: [SMTR25/WISH](https://github.com/SMTR25/WISH)
- **在线演示**: [https://smtr25.github.io/WISH/index.html](https://smtr25.github.io/WISH/index.html)

如有问题或建议,欢迎提交Issue!

## 📄 License

本项目仅供学习和粉丝交流使用。

所有图片、视频版权归SM Entertainment所有。

## 🙏 致谢

- 感谢SM Entertainment创造的精彩音乐
- 感谢NCT WISH全体成员带来的正能量
- 感谢所有粉丝的支持和贡献

---

**Made with 💖 by NCTzen**

*WISH FOR OUR WISH* 🌟
