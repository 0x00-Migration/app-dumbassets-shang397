# DumbAssets for Dopame OS

## 1. 项目简介与开源协议

本仓库是将开源资产管理应用 [DumbWareio/DumbAssets](https://github.com/DumbWareio/DumbAssets) 迁移至 Dopame OS 的适配版本，用于记录个人或团队资产、子组件、保修期、维护事件以及照片/票据/手册等附件。

本项目沿用上游仓库的 GNU General Public License v3.0（GPL-3.0）开源协议，完整协议文本保留于仓库根目录的 [LICENSE](./LICENSE)。

## 2. 默认登录信息

- 默认 PIN：`1234`
- 覆盖方式：通过环境变量 `DUMBASSETS_PIN` 自定义 PIN；设置为空字符串可关闭 PIN 校验。

## 3. 核心功能验证步骤

在完成依赖安装与构建（`bun install`、`acdev check`、`acdev build`）并启动应用（`acdev dev`）后，按以下步骤验证：

1. **输入 PIN 进入**
   - 打开应用窗口，页面重定向至 `/login`。
   - 依次输入默认 PIN `1234`，自动提交并跳转至主界面仪表盘。
2. **新建资产并添加子组件**
   - 点击侧边栏 `Add Asset`，填写资产名称（如 `Workstation`）、制造商、型号、序列号并保存。
   - 在左侧列表选中该资产，点击右侧 `Components` 区域的 `+ Add Component`，填写子组件名称、型号、序列号并保存，确认子组件显示在对应资产下。
3. **上传照片和票据**
   - 编辑上述资产或子组件，展开 `File Attachments` 折叠区。
   - 分别通过 `Photo` 选择图片文件、通过 `Receipt` 选择图片或 PDF 票据并点击 `Save`。
   - 保存后在详情区确认照片缩略图与票据入口正常加载；如需删除附件或资产，点击删除按钮并在应用内确认弹窗中点击 `Confirm`。
4. **按名称/型号/序列号搜索与加标签筛选**
   - 编辑资产时在 `Tags` 输入框输入标签并按回车添加后保存。
   - 在侧边栏搜索框输入资产名称、型号或序列号，确认列表实时过滤。
   - 点击列表项或详情页中的标签，确认搜索框自动填入该标签并筛选出对应资产；点击清除筛选按钮可恢复完整列表。
5. **关窗重启持久化验证**
   - 关闭应用窗口并重新启动应用（或执行 `acdev stop` 后重新 `acdev dev`）。
   - 重新输入 PIN `1234` 登录后，确认先前创建的资产、子组件、标签及上传的照片/票据仍完整保留。

## 4. 迁移改动说明

- **应用入口与打包配置（`acde.config.jsonc`、`package.json`）**：将应用配置为 `"entry": "/"`、`"framework": "none"`、`"public": "public"`、`"backend": { "entry": "server.js", "port": 3000 }`，由 Express 后端接管页面与 API，`acde-listen.js` 自动接管 `app.listen(PORT)` 为 Unix socket；合并上游依赖并移除 `"type": "module"` 以兼容原有 CommonJS 模块。
- **数据目录持久化（`server.js`、`warrantyCron.js`）**：将 `DATA_DIR` 指向环境变量 `ACDE_APP_DATA`（本地运行回退至 `data/`），启动时递归创建 `DATA_DIR` 及 `Images`、`Receipts`、`Manuals` 子目录；所有 JSON 读写、上传落盘（`multer`）与文件删除均落在 `DATA_DIR`，不向只读应用包目录写入。
- **Cookie、Helmet 与 CORS 适配（`server.js`、`middleware/cors.js`、`public/config.js`）**：针对 `http://acde.local` 非 HTTPS 虚拟源，关闭强制 `Secure` Cookie 与 HSTS/COEP/COOP/X-Frame-Options 限制，将登录与会话 Cookie 调整为 `SameSite=Lax`、`Path=/`，并将 `http://acde.local` 加入 CORS 允许来源（同时修正 `origin: true` 与 `credentials: true` 的组合）。
- **静态资源本地化与 Service Worker 禁用**：通过 `postinstall` 将 `chart.js` 的 UMD 文件同步至 `public/js/chart.js`，并将浏览器端引用的 `src/services/{fileUpload,render}/*.js` 同步至 `public/src/services/` 随 `.acde/web/` 打包；禁用 `public/helpers/serviceWorkerHelper.js` 中的 Service Worker 注册并跳过 Dopame 下的 PWA manifest 生成。
- **运行时兼容性修复**：将默认时区改为 `Asia/Shanghai`；在未配置 `APPRISE_URL` 时跳过通知入队与外部 `apprise` 进程调用；将 6 处浏览器原生 `confirm()` 替换为应用内非阻塞确认弹窗（`#confirmModal`）。

## 5. 总管 AI 可操作性说明

为使 AI Agent 仅通过语义树即可完成登录、录入、上传、搜索筛选与删除等操作，在不改变原有 CSS 布局与选择器的前提下，补充了以下语义化属性：

- **输入与表单控件**：为登录页 4 位 `.pin-input` 补充 `aria-label="PIN digit 1..4"`；为搜索框 `#searchInput`、文件上传控件、设置项复选框补充 `aria-label`；为导入映射中的全部 `<select>` 补齐 `<label for="...">` 关联。
- **弹窗与折叠区**：为 `#assetModal`、`#subAssetModal`、`#importModal`、`#settingsModal` 添加 `role="dialog"`、`aria-modal="true"` 及 `aria-labelledby`；为确认弹窗 `#confirmModal` 添加 `role="alertdialog"`、`aria-modal="true"`、`aria-labelledby` 和 `aria-describedby`；为 `.collapsible-header` 补充 `role="button"`、`tabindex="0"`、动态 `aria-expanded` 与键盘触发。
- **可点击元素与纯图标按钮**：为 `.asset-item`、`.sub-asset-item`、`.asset-tag`、`.tag`、`.dashboard-card` 与模态框 `.close-btn` 补充 `role="button"`、`tabindex="0"`、`aria-label` 与 Enter/Space 键盘响应；为详情页及列表中的返回、复制链接、编辑、删除、移除标签、排序及清除筛选等纯图标按钮补充可读 `aria-label`。

## 6. AI 工具使用声明

本应用的迁移适配、语义化改造与文档编写使用了 Gemini、Hermes 与 Antigravity 辅助开发与验证；开发过程中仅参考了 Dopame OS 公开文档（https://docs.dopame.ai/）。
