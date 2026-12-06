# furina-assets

[芙宁娜 Live2D](https://zjkl0330.github.io/Live2D/) 的运行时资源，独立成库只为走 jsDelivr CDN。

主仓库 `zjkl0330/Live2D` 有 142 MB 历史素材（原始 `.moc3`、PSD、其他角色），超过 jsDelivr 的 50 MB 包上限会被拒。这里只放页面真正下载的 4 个文件，共约 2.4 MB。

```
furina-mini/
  furina-mini.js      渲染器（自写 WebGL，无 Cubism Core）
  furina-mesh.bin     量化网格（2.3 万顶点 / 4 列交错）
  furina-atlas.webp   图集
  furina-wand.webp    权杖贴图
```

引用方式：

```
https://testingcf.jsdelivr.net/gh/zjkl0330/furina-assets@<commit-sha>/furina-mini/furina-mini.js
```

主仓库 `furina-mini/` 目录是唯一事实来源，改完那边再同步到这里。
