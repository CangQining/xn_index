# Mikutap 本地版

这是从 https://aidn.jp/mikutap/ 抓取的本地可运行版本。

## 文件结构

```
mikutap_local/
├── index.html          # 主页面
├── css/                # 样式文件
│   ├── mikutap.css
│   └── common.css
├── js/                 # JavaScript 文件
│   ├── mikutap.js
│   ├── pixi.min.js
│   ├── TweenMax.min.js
│   ├── jquery.min.js
│   └── common.js
├── images/             # 图片文件
│   ├── twitter_w.png
│   ├── facebook_w.png
│   └── google_w.png
└── data/               # 音频数据
    ├── main/           # 主音效 (32 个)
    │   ├── 0.mp3 - 31.mp3
    │   └── main.json
    └── track/          # 轨道音效 (11 个)
        ├── 0.mp3 - 10.mp3
        └── track.json
```

## 使用方法

1. 直接在浏览器中打开 `index.html` 文件
2. 点击 "START" 按钮开始
3. 使用键盘 A-Z 键或鼠标点击来创作音乐

## 功能说明

- **键盘操作**: 按下键盘上的 A-Z 键可以发出不同的声音
- **鼠标操作**: 点击屏幕上的方块可以发出声音
- **自动播放**: 开启后会自动播放音乐
- **反馈模式**: 开启后会有视觉反馈
- **回溯模式**: 开启后可以回溯之前的音符

## 注意事项

- 本资源仅供个人学习和研究使用
- 原网站版权归 aidn.jp 所有
- 建议在现代浏览器中使用（Chrome、Firefox、Edge 等）

## 抓取时间

2026-03-26
