# 手机前端与云端构建

本分支提供手机端界面适配，以及独立的 **Mobile web preview** 构建工作流。

## 本次范围

- 适配设备宽度、顶栏与侧栏的刘海屏安全区，保留双指缩放。
- 手机端侧栏使用抽屉，即使桌面偏好设为不可折叠，也不会挤占手机内容区。
- 页面切换后关闭侧栏；侧栏宽度随小屏幕收缩。
- 顶栏隐藏桌面快捷键提示和版本文字，增大导航触摸区域。
- 提供 Web App Manifest 和主屏幕图标元数据。
- 不包含 Go 后端、数据库、Runner、Worker 或 Agent 执行环境的部署改造。
- 不是 Android APK，也没有 Termux 后端移植或离线服务缓存。

## 云端构建

推送 mobile-web 分支的前端或工作流变更，会运行
.github/workflows/mobile-web.yml。它只在 GitHub 的 Ubuntu runner 上执行
依赖安装、Next.js 静态导出和打包，不执行回归、模拟或其他测试。

构建固定启用项目已有的 NEXT_PUBLIC_MOCK=1 演示模式。
页面展示演示数据，不需要真实 LLM API Key，也不执行实际 Agent 工具任务。
这是演示应用的构建模式，不是测试任务；产物不能作为完整 ARTEX 服务使用。

工作流支持 workflow_dispatch；GitHub 要求工作流先存在于默认分支，
才会提供手动运行入口。在此之前直接推送本分支即可触发。

## 产物和访问方式

在 GitHub 仓库的 Actions 页面打开 **Mobile web preview** 的成功运行，
下载 artex-mobile-preview-<运行序号>，其中包含：

- site.tar.gz：已构建的 HTML、JavaScript、CSS 和图片。
- README.md：本说明。
- LICENSE：上游许可证。
- REVISION：对应的源码提交。

解开 site.tar.gz，将其中内容交给现有的 HTTPS 静态站点服务。
网站必须挂在独立域名的根路径 /，不是 /ARTEX/ 子路径。
静态服务器需要按目录返回 index.html，不存在的资源应返回 404；
无需 Node.js 进程、PostgreSQL 或任何 /api 反向代理。

在手机浏览器中访问这个站点地址。是否支持“添加到主屏幕”，
以及入口名称，取决于浏览器；本次没有实现 Service Worker 离线运行。

构建工作流只上传可下载产物，不会自动创建服务器或发布线上站点。
不要在演示页面输入真实 API Key、密码或其他凭据。
