# Quick Launch

基于 [Metrix.Bar](https://metrix.bar) 的菜单栏快速启动面板，单文件 `.bar` 看板，数据保存在本地。

![界面](screenshot.jpg)

## 功能

- 拖拽管理：拖入面板添加，拖到分组标签归类，拖到磁贴上调整顺序
- 右键菜单：打开、置顶、重命名、自定义图标（Iconify）、分组、排序、移除
- 搜索过滤，回车启动第一个匹配项
- 可选显示启动次数、按启动次数自动排序
- 跟随系统深浅色外观

## 安装

1. 安装 [Metrix.Bar](https://metrix.bar/download)
2. 导入 `quick-launch.bar`
3. 建议将面板打开方式设为「窗口」

拖拽添加的磁贴自带文件授权，重启后有效，无需额外配置。

## 配置

| 参数 | 默认 |
| --- | --- |
| 打开启动项后自动关闭面板 | 关闭 |
| 显示启动次数 | 关闭 |
| 按启动次数自动排序 | 关闭 |

磁贴、分组与启动计数保存在本地 SQLite。

## 更新

避免删除后重新导入，会生成新实例并清空本地数据。启用本地 API 后可原地替换源码：

```bash
ETAG=$(curl -s -D - -o /dev/null http://127.0.0.1:6387/v0/dashboards/quick-launch/source \
  -H "Authorization: Bearer <token>" | grep -i etag | tr -d '\r' | sed 's/.*: //')

curl -X PUT http://127.0.0.1:6387/v0/dashboards/quick-launch/source \
  -H "Authorization: Bearer <token>" -H "If-Match: \"$ETAG\"" \
  -H "Content-Type: text/plain; charset=utf-8" \
  --data-binary @quick-launch.bar
```

## 许可

[MIT](LICENSE)
