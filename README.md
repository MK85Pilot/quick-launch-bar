# Quick Launch

一个跑在 [Metrix.Bar](https://metrix.bar) 菜单栏里的快速启动面板。单文件 `.bar`，没有构建步骤，没有依赖，数据全在本地。

起因是想要个 GeekDesk 那样的东西，但我只需要几个常用的快捷方式，不值得为它装一个常驻软件。Metrix.Bar 正好能干这个：一个 `.bar` 文件就是一块看板，图标直接长在菜单栏上。

`demo.html` 是最早的样子稿，面板样式按它来的。

## 能做什么

- 应用、文件、文件夹拖进面板就能启动
- 磁贴拖到分组标签上完成归类，拖到别的磁贴上调整顺序
- 右键磁贴：打开、置顶、重命名、换图标（填 Iconify 名称）、分组、排序、移除
- 右键空白处：新建分组、调整分组优先级
- 搜索框回车直达第一个匹配项
- 可选：显示启动次数、按启动次数自动排序
- 跟随系统深浅色

磁贴、分组、启动计数都存本地 SQLite，不联网。

## 安装

1. 装 [Metrix.Bar](https://metrix.bar/download)
2. 主窗口 → 导入 `.bar…` → 选 `quick-launch.bar`
3. 建议把面板打开方式设成「窗口」，拖东西进去的时候不会失焦消失
4. 从桌面把应用拖进来

拖拽添加的磁贴自带授权，重启后依然有效，不需要额外配置。

## 关于授权目录

文件顶部的 `<permissions>` 里写死了两个目录（个人桌面和公共桌面），这是给「直接编辑源码 / API 批量写入」的磁贴用的。普通拖拽用不到它，换成你自己的目录也不影响其它功能。

## 更新

别删了重装。Metrix.Bar 里再次导入同一个 `.bar` 会生成一个全新实例，磁贴、分组、计数、设置全部清零，而且救不回来。

更新的正确姿势是开一下本地 API（Agent 页 → 启用本地 API），然后：

```bash
ETAG=$(curl -s -D - -o /dev/null http://127.0.0.1:6387/v0/dashboards/quick-launch/source \
  -H "Authorization: Bearer <你的令牌>" | grep -i etag | tr -d '\r' | sed 's/.*: //')
curl -X PUT http://127.0.0.1:6387/v0/dashboards/quick-launch/source \
  -H "Authorization: Bearer <你的令牌>" -H "If-Match: \"$ETAG\"" \
  -H "Content-Type: text/plain; charset=utf-8" \
  --data-binary @quick-launch.bar
```

原地替换，数据无损。

## License

[MIT](LICENSE)
