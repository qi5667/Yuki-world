# Yuki world

[在线体验 Yuki world →](https://yuki-world-wangyuqi77.top/)

正式网站由 EdgeOne 托管；本仓库提供脱敏演示源码。

![Yuki world 森屿首页](yuki-world-preview.jpg)

一个可以散步、探索经历、种下植物的 3D 森屿。使用 Vite + Three.js，包含可行走人物、北京时间日月时钟、内容卡片和互动花园。

本仓库提供**脱敏演示源码**，内容均为示例。个人简历文件、联系方式、背景音乐、原始照片和旧仓库历史不在此仓库中。首页展示图来自个人网站，演示数据与正式网站不同。

## 本地运行

下载并解压 Yuki-world-source.zip，进入解压后的 Yuki-world 文件夹。安装 Node.js 20.19 或更高版本，然后执行：

```sh
npm ci
npm run dev
```

打开终端显示的本地地址。验证与构建：

```sh
npm test
npm run build
```

## 修改内容

- src/portfolio.json：个人信息与四个模块。当前使用演示数据，不含真实简历。
- src/character.js：立体人物与走路动作；src/island.js：森屿场景。
- src/work-panel.js、src/exhibits.js：卡片切换和动画。
- src/garden*.js、shared/garden-spec.js：播种、浇水、删除、成长与成就图片。
- 本地花园数据保存在 .local/，不会进入发布包。

默认不提供联系入口、简历下载或音乐。自用时可在本地配置这些内容，但请自行确认后再公开。上传公开仓库前需重新检查 portfolio.json 与 public/。

## 托管

构建产物在 dist/。纯展示可使用静态托管；共享花园还需要将 dist/edge-functions/api/garden.js 配置为 /api/garden 的 Edge Function，并绑定 YUKI_GARDEN KV。仅上传静态文件无法使用多人共享花园。生产环境请配置限流、配额与数据备份。

## 致谢

- 初始灵感与模板：[island-portfolio](https://github.com/panggungunvibe/island-portfolio)
- 交互参考：[guanmo-ai](https://github.com/guanmo-ai)

代码许可见 LICENSE。截图与定制人物形象不额外授予肖像或素材再利用许可。
