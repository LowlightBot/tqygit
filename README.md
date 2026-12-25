# 浪漫告白网页简介

> 🌍 可能是全世界最没用的开源项目之一——不能提高工作效率，也不能帮你赚钱，只能帮你把喜欢说得浪漫一点。

<p align="center">
  <a href="https://github.com/YU123-ZZZ/romantic-gift-web/stargazers"><img src="https://img.shields.io/github/stars/YU123-ZZZ/romantic-gift-web?style=for-the-badge&logo=github&label=Stars&color=ff69b4" alt="Stars"></a><a href="https://github.com/YU123-ZZZ/romantic-gift-web/forks"><img src="https://img.shields.io/github/forks/YU123-ZZZ/romantic-gift-web?style=for-the-badge&logo=github&label=Fork&color=8a7dff" alt="Fork"></a><a href="https://github.com/YU123-ZZZ/romantic-gift-web/watchers"><img src="https://img.shields.io/github/watchers/YU123-ZZZ/romantic-gift-web?style=for-the-badge&logo=github&label=Watch&color=00bcd4" alt="Watch"></a><a href="https://github.com/YU123-ZZZ/romantic-gift-web/issues"><img src="https://img.shields.io/github/issues/YU123-ZZZ/romantic-gift-web?style=for-the-badge&logo=github&label=Issues" alt="Issues"></a><a href="https://github.com/YU123-ZZZ/romantic-gift-web"><img src="https://komarev.com/ghpvc/?username=YU123-ZZZ-romantic-gift-web&label=Views&color=ff69b4&style=for-the-badge" alt="Views"></a>
</p>

这是一个用原生 `HTML + CSS + JavaScript + Canvas` 开发的浪漫礼物网页。

这个没用的项目适合把一句普通的“喜欢你”，变成一份认真准备过的惊喜。

整个项目只有几个文件，不需要安装依赖，也不需要数据库。想做成自己的版本，只要换掉文字、图片、音乐和密码就够了。

> 默认访问密码：`888888`  
> 默认入口：`index.html`

## 效果介绍与流程

这不是普通的登录页，而是一段有节奏的浪漫惊喜流程：

1. 登录页以模糊背景、环境光和飘落樱花营造氛围。
2. 输入正确密码后进入礼物页。
3. 点击礼物，背景音乐开始播放，烟花在夜空中绽放。
4. 自定义悄悄话以玻璃拟态弹窗陆续出现。
5. 最后由大量小弹窗组成爱心，并触发爱心爆炸。
6. 用户可以开关音乐、烟花，或进入只看烟花的“纯享模式”。

它适合用于：

- 表白、纪念日、生日和节日祝福
- 电子礼物
- 婚礼邀请或情侣回忆页的开场
- 把照片、情话和喜欢的音乐组合成私人惊喜
- 学习原生 HTML、CSS、JavaScript、Canvas 粒子动画

## 功能清单

- 密码解锁与错误抖动提示
- 手机与桌面端自适应
- Canvas 樱花飘落与点击生成花瓣
- 背景音乐播放/暂停
- 多种 Canvas 烟花及点击放烟花
- 磨砂玻璃风格玻璃弹窗
- 自定义弹窗对话数组
- 爱心形状弹窗庆典
- 爱心粒子爆炸
- 烟花纯享模式
- 无第三方依赖，可离线运行

## 文件说明

```text
.
├─ index.html             登录页，也是首页
├─ gift.html              浪漫礼物、烟花、弹窗和音乐主页面
├─ bg.png                 登录页背景图
├─ zhu.png                登录页站点图标
├─ gift.png               礼物页站点图标
├─ music.mp3              背景音乐
└─ README.md              项目介绍与修改教程
```

`bg.png`、`zhu.png`、`gift.png` 当前是公开版占位图片，可以直接换成自己的照片或图标。

## 快速开始

1. 下载整个项目文件夹。
2. 双击 `index.html`。
3. 输入默认密码 `888888`。
4. 点击“解锁浪漫惊喜”。
5. 进入礼物页后点击礼物图标。

可自行本地部署查看

## 如何修改成自己的

建议先复制一份项目作为备份，再使用 VS Code等文本编辑器修改。让AI改最方便。

### 1. 修改访问密码

打开 `index.html`，搜索：

```javascript
const DEFAULT_PASSWORD = '888888';
```

把 `888888` 改成你想使用的密码

注意：这是前端演示性质的密码，任何人都能通过查看网页源代码找到它。它适合制造仪式感，不适合专业的保护隐私、账号、真实机密或付费内容。隐私性自行修改。

### 2. 修改登录页文字

打开 `index.html`，搜索并修改这些内容：

```html
<title>浪漫告白礼物 · 解锁心意</title>
<h1>有一份心意，等你开启</h1>
<p class="subtitle">这里可以写给 TA 的提示语</p>
<button id="loginBtn">解锁浪漫惊喜</button>
```

登录成功、密码错误等提示位于 `showToast(...)` 附近，也可以替换成更符合你们故事的文字。

### 3. 修改开场和惊喜提示

打开 `gift.html`，搜索：

```html
<div class="tap-hint">轻轻一点，让烟花替你说出藏在心里的话</div>
<div class="surprise-popup" id="surprisePopup">别走，后面还有惊喜...</div>
```

只改标签中间的中文即可。

### 4. 修改弹窗

打开 `gift.html`，搜索：

```javascript
const MESSAGES = [
```

把数组改成自己的句子：

```javascript
const MESSAGES = [
    "第一次遇见你的那天，我记了很久",
    "谢谢你让普通的日子变得闪闪发光",
    "想陪你看很多很多次日落",
    "愿今后的每一个纪念日都有我",
    "这场烟花，只为你绽放",
];
```

每句话要放在英文引号中，句尾用英文逗号分隔。文字太长时弹窗会自动换行，建议美观每句控制在15个汉字以内。

### 5. 修改爱心弹窗文字

打开 `gift.html`，搜索：

```javascript
const chars = ["专属", "礼物", "惊喜", "心意", "模板", "喜欢吗？"];
```

可以改成姓名、昵称或短句。再搜索：

```javascript
text = "喜欢吗？";
```

这里是最后一个固定弹窗的文字。短词更容易排成清晰的爱心轮廓。

### 6. 替换图片

最简单的方法是用自己的图片覆盖同名文件：

- `bg.png`：登录页背景，建议使用横向或正方形图片，主体放在中间。
- `zhu.png`：登录页浏览器图标。
- `gift.png`：礼物页浏览器图标。

保留 PNG 格式和原文件名，就不需要改代码。如果要使用其他文件名或格式，请同步修改 HTML 中所有对应的 `href`、`src` 或 CSS `url(...)`。

注意图片文件大小

### 7. 替换背景音乐

准备一首 MP3，重命名为 `music.mp3`，覆盖项目里的同名文件。对应代码是：

```html
<source src="music.mp3" type="audio/mpeg">
```

音量在 `gift.html` 中修改：

```javascript
bgm.volume = 0.6;
```

有效范围是 `0` 到 `1`。建议设置在 `0.3` 到 `0.7` 之间。公开发布时，请确认自己有权使用所选音乐。

浏览器通常禁止页面在用户没有操作时自动播放音频，因此本没用的项目会在收礼人点击礼物后播放，这是正常行为。

### 8. 修改时间节奏

打开 `gift.html`，可按下表搜索并调整：

| 代码 | 默认效果 | 修改建议 |
| --- | --- | --- |
| `setTimeout(startPopups, 5000)` | 点击礼物 5 秒后出现弹窗 | `3000` 更紧凑，`8000` 更舒缓 |
| `setTimeout(triggerSurprise, 35000)` | 35 秒后开始最终惊喜 | 可改为 `20000` 提前触发 |
| `duration = 4000` | 普通弹窗显示 4 秒 | 建议 `2500`～`6000` |
| `}, 250)` | 每 0.25 秒尝试生成弹窗 | 数字越小越密集 |

单位都是毫秒，`1000` 毫秒等于 1 秒。

### 9. 调整樱花

打开 `index.html`，搜索 `const CONFIG = {`：

| 参数 | 作用 | 建议范围 |
| --- | --- | --- |
| `petalOpacity` | 花瓣透明度 | `0.3`～`1` |
| `petalCount` | 同屏花瓣数量 | `20`～`100` |
| `petalSizeMin` | 最小花瓣尺寸 | `1`～`8` |
| `petalSizeMax` | 最大花瓣尺寸 | `10`～`35` |
| `fallSpeedMin` | 最慢下落速度 | `0.3`～`3` |
| `fallSpeedMax` | 最快下落速度 | `1`～`5` |

`petalCount` 太大可能让旧手机卡顿。

### 10. 调整烟花和爱心

打开 `gift.html`：

- 搜索 `Math.random() < 0.02`：数字越大，自动烟花越密集。
- 搜索 `particles.length > 500`：`500` 是粒子总数上限。
- 搜索 `const heartPopupCount = 120`：控制组成爱心的弹窗数量。
- 搜索 `const baseScale = 22`：控制弹窗爱心的整体大小。
- 搜索 `const heartHues`：控制爱心爆炸的粉色、红色系色相。

推荐先小幅调整并在手机上测试。粒子和弹窗数量越多，对设备性能要求越高。

## 如何删除不需要的网页模块

修改前先备份。下面的方法按标记删除，不要只删一半标签或函数。

### 删除赞赏二维码

`index.html` 和 `gift.html` 都有赞赏入口。在这两个文件中搜索 `[可选模块：赞赏入口]`，分别删除：

1. “样式开始”到“样式结束”之间的 CSS。
2. “HTML 开始”到“HTML 结束”之间的 HTML。
3. “脚本开始”到“脚本结束”之间的 JavaScript。

### 删除登录密码，直接打开礼物页

1. 删除 `gift.html` 的 `<head>` 中检查 `sessionStorage` 的整段 `<script>`。
2. 如果是本地使用，之后直接打开 `gift.html`。
3. 如果要让 GitHub Pages 直接展示礼物页，把修改后的 `gift.html` 内容保存为 `index.html`，并保留项目里的图片和音乐。

不要只把密码改成空字符串，否则页面仍然会显示登录界面。

### 删除背景音乐

在 `gift.html` 中完成以下操作：

1. 删除 `<audio id="bgm" loop>...</audio>`。
2. 删除控制栏中 `id="musicBtn"` 的按钮。
3. 删除 `startShow()` 中的 `toggleMusic();`。
4. 删除 `toggleMusic()` 函数。
5. 删除变量 `audioPlaying`、`bgm` 和 `musicBtn` 的声明。
6. 不再需要时删除 `music.mp3`。

这些步骤要一起完成，否则 JavaScript 会查找不存在的音频元素。

### 不显示随机情话弹窗

在 `gift.html` 的 `startShow()` 中删除：

```javascript
setTimeout(startPopups, 5000);
surpriseTimerId = setTimeout(triggerSurprise, 35000);
```

这样会保留烟花和音乐，但不会自动开始普通弹窗及最终爱心流程。若还要完全精简源码，可继续删除 `startPopups()`、`triggerSurprise()`、爱心弹窗相关函数和 `.popup`、`.heart-popup` 样式；这属于进阶修改，建议每删一段就刷新测试。

### 默认关闭烟花

搜索：

```javascript
let fireworksEnabled = true;
```

改成：

```javascript
let fireworksEnabled = false;
```

如果要完全移除烟花，需要同时删除 `<canvas id="fireworks">`、烟花控制按钮、烟花类、粒子类和动画循环，改动范围较大，不建议新手直接删除。

### 删除纯享模式按钮

删除控制栏中 `id="pureModeBtn"` 的按钮即可隐藏入口。未调用的 `togglePureMode()` 函数可以保留，不影响页面运行；想整理源码时再删除函数及对应变量、横幅和 CSS。

## 常见问题

### 正确密码无法进入

确认修改的是 `index.html` 中的 `DEFAULT_PASSWORD`，英文引号和分号没有被删除。密码比较区分字符，复制时不要带空格。

### 直接打开 gift.html 又回到登录页

这是登录保护逻辑。请从 `index.html` 登录，或按照“删除登录密码”章节移除检查脚本。

### 音乐没有声音

确认 `music.mp3` 位于项目根目录、文件本身可播放、浏览器标签没有静音，并且已经点击礼物。

### 页面在手机上卡顿

降低 `petalCount`、`heartPopupCount` 和粒子上限，把背景图片压缩到 2 MB 以内，并适当降低烟花概率。

## 版权与作者注意事项

所有项目代码、文档和随项目发布的资源均保留作者署名信息；二次使用时请保留源码中的版权注释和本节作者链接。

- GitHub：[https://github.com/YU123-ZZZ](https://github.com/YU123-ZZZ)
- 吾爱破解：[https://www.52pojie.cn/home.php?mod=space&uid=2394304](https://www.52pojie.cn/home.php?mod=space&uid=2394304)

## 赞赏作者

如果这个没用的项目帮你把一句难开口的话变成了一场浪漫，欢迎请作者喝杯奶茶。

<p align="center">
  <img src="./support-qrcode.png" width="480" alt="微信与支付宝赞赏二维码">
</p>
