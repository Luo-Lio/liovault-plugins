# LioVault 插件分发

主程序从本仓 `plugins` Release 读取在线插件清单：

```text
https://github.com/Luo-Lio/liovault-plugins/releases/download/plugins/plugins.json
```

## 当前插件

| 插件 | 名称 | 版本 | 状态 |
| --- | --- | --- | --- |
| `tskx` | 闪耀星骑士 | 1.0.3 | 已发布 |
| `dotabyss` | 像素深渊 | 1.0.3 | 已发布 |
| `aoharu` | 青春女友 | 1.0.2 | 待发布 |

Aoharu 已进入在线清单，状态为不可下载并显示「待发布」，正式发布前不可下载安装；`aoharu-1.0.2.zip` 暂不上传 Release。

## 安装

在主程序的「设置 → 插件」或主页「浏览插件」里从在线仓库安装。离线导入只接受同源签名包，安装前会校验 Ed25519 签名与逐文件 SHA-256。

## 发布

`packages/` 放签名 zip，`plugins.json` 由主程序的 `tools/build_plugin_index.py` 生成。发布状态维护在 `release-status.json`，生成时通过 `--status-file` 指定；上传时把 `plugins.json` 与 zip 一起放到 `plugins` Release 资产。清单按插件 id 保留已上传的全部版本，顶层取最新稳定且未撤回的版本，每个版本记录各自的 SHA-256 与大小。
