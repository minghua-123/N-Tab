# MEMORY.md — N-Tab 项目长期记忆

## 项目概况

- **项目**：N-Tab Chrome 扩展（标签页管理，对标 OneTab）
- **当前版本**：3.2.0（从 3.1.0 升级）
- **工作区**：`e:\Project\N-tab插件改版\N-Tab-3.1.0\`
- **技术栈**：Manifest V3、Mithril.js、Sortable.js、Bootstrap 3、jQuery

## 关键安全背景

原版 3.1.0 被微软禁用，原因是 `js/hm.js` 将百度统计上报数据劫持到第三方服务器 `csm.lulua.net`。3.2.0 已完全清除此恶意代码并强化 CSP。

## 数据存储架构

- 标签组数据以分片方式存储在 `chrome.storage.local`
- 分片键名：`tabGroups_0`, `tabGroups_1`, ..., `tabGroups_{num-1}`, `tabGroups_num`（记录总片数）
- 删除组分片键名：`del_tabGroups_0`, ..., `del_tabGroups_num`
- 单片最大 102400 字节
- 设置/Token 存储在同一 storage 但不同键名下，备份/清空操作不影响它们

## 3.2.0 新增功能一览

| 功能 | 实现方式 |
|------|---------|
| 快捷键禁用 | `shortcutSaveAllEnabled`/`shortcutSaveCurrentEnabled` 存 storage，background.js 读取判断 |
| 网格布局 | CSS 类 `.layout-grid-2/3/4`，`applyLayout()` 函数，存 `layoutMode` |
| 暗色模式 | `body.dark-mode` CSS，`applyDarkMode()` 函数，存 `darkMode` |
| 壁纸 | base64 存 `wallpaperData`，`applyWallpaper()` 函数，3MB 限制 |
| 数据备份 | JSON 导出/导入（支持3种历史格式），`#backupPanel` 路由 `#backup` |
| 数据稳定性 | saveShardings 原子写入 + JSON 预校验 |

## 开发注意事项

- Chrome 扩展快捷键**无法**通过 JS API 修改，只能让用户去 `chrome://extensions/shortcuts` 手动改
- 导入备份时需支持 3 种历史格式：新版 `{version, tabGroups, delTabGroups}`、旧版纯数组、旧版 `{tabGroups}` object
- CSP 不允许 `unsafe-eval`，所有动态代码执行方式均需避免
- CSP `img-src 'self' data: http: https:` — 需允许外部 favicon 加载（标签页图标均为外部 URL）
- `workbench.js` 约 3200 行，所有路由切换都需同步 hide/show `#backupPanel`

## 最后更新

2026-04-23
