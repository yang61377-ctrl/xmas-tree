# 圣诞树 · 粒子动画（HTML + Canvas，零依赖）

两个可直接开箱用的网页版粒子圣诞树：

| 版本 | 风格 | 在线预览 |
|---|---|---|
| 经典版 | 深绿金粒子树 + 彩灯 + 飘雪（Canvas 2D） | https://yang61377-ctrl.github.io/xmas-tree/ |
| 冰湖版 | 雪白粒子树 + 光环 + 雪花 + 冰湖倒影 + 开场落星（Canvas 2D） | https://yang61377-ctrl.github.io/xmas-tree/white/ |
| 3D 版 | Three.js 真 3D 粒子，可拖拽旋转，带景深与倒影 | https://yang61377-ctrl.github.io/xmas-tree/three/ |

![冰湖版预览](docs/preview.png)

---

## 特性

- **单文件**：每个版本只有一个 `index.html`，无构建、无依赖、断网可跑
- **9:16 竖屏**：冰湖版按手机竖屏设计，可直接录屏发抖音/视频号
- **3D 粒子**：用 Canvas 2D 做透视投影与绕 Y 轴旋转，2200+ 粒子组成螺旋树
- **开场动画**：光点下落 → 落地涟漪 → 树从下往上生长 → 标题淡入
- **可调参数**：页面右上角面板可直接改标题、副标题、配色、开关、雪量，设置存 localStorage
- **冰湖倒影**：树与光环在水面实时镜像
- **零成本部署**：丢进任意静态托管即可（GitHub Pages / Vercel / 对象存储）

## 目录结构

```
.
├── index.html          # 经典版（深绿金）
├── white/
│   └── index.html      # 冰湖版（雪白，9:16，含开场动画）
├── docs/
│   └── preview.png     # 预览图
├── LICENSE
└── README.md
```

## 本地运行

直接双击 `index.html`，或用任意静态服务器：

```bash
python -m http.server 8080
# 打开 http://localhost:8080
```

## 自定义

### 方式一：页面内改（推荐）

打开页面 → 右上角 **✳** → 改标题/副标题/配色/开关/雪量，自动保存。

### 方式二：改代码

每个文件顶部有 `DEFAULTS` 常量：

```js
var DEFAULTS = {
  title: 'Merry Christmas',
  sub: '2 0 2 6',
  palette: 'white',   // white | ice | gold
  snowfall: true,
  codeRain: true,
  rings: true,
  reflection: true,
  snow: 1
};
```

### 常用 URL 参数

| 参数 | 作用 | 示例 |
|---|---|---|
| `at` | 快进开场动画（秒），负数可回退 | `?at=6` 直接看完整树 |

## 部署

### GitHub Pages（本仓库的方式）

1. 把文件推到仓库 `main` 分支
2. Settings → Pages → Source 选 `main` / `/ (root)`
3. 等 1 分钟，访问 `https://<用户名>.github.io/<仓库名>/`

### 其他

Vercel、Netlify、Cloudflare Pages、腾讯云 CloudBase 静态托管都可直接上传。

> 提示：阿里云 OSS / 腾讯云 COS 的默认域名访问 html 会强制下载，需要自定义域名才能在线渲染。

## 兼容性

- Chrome / Edge / Safari / Firefox 最新版
- 微信内置浏览器、抖音内置浏览器可直接打开
- iOS 播放音乐需要先把静音开关拨到响铃（经典版有音乐，冰湖版默认无音乐）

## License

MIT © 2026 yang61377-ctrl

可自由使用、修改、商用、二次分发，保留版权声明即可。

## 说明

- 全部代码原创，未使用任何第三方库、字体或图片素材
- 树、雪花、光环、湖面均为 Canvas 实时绘制
- 如需真正的 WebGL / Three.js 三维版本，可在此仓库基础上扩展
