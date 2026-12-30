# 工具前端

待办根据传输会话接口返回的 unified 显示本站统一登录入口，默认仍为密码登录。仅在后端确认已登录时显示任务。

当前源码及部署版本为 `v4.4.0`，「信息同步」为传输工具在站内的名称。浏览器页签与「常用工具」左侧品牌图标统一使用 `src/assets/wrench.png`，页签 ICO 包含 16／32／48／64／128／256 px；桌面品牌图标 36 px、手机 28 px。首页主标题、顶部说明、卡片描述及底部注释保持紧凑单行，四张竖向卡片和信息同步入口保留，可见文案统一为 Todoist。此前随机密码页新增字符类别勾选，文本加解密页默认解密并支持成功后自动复制，随机密码页密码位数默认 10 位。加解密与随机密码页保持一屏展示，原共享登录、传输服务及 Java 接口不变。

待办写入成功但读取失败时会保留「待同步」，请手动刷新核对，避免重复提交。定时任务仅演示，不保存。文本加解密会向服务端发送密钥和文本，请勿输入敏感信息。

Vue 3／Vite 前端，提供首页、加解密、随机密码、todoist 与信息同步页面。使用 Node.js 24 LTS（至少 24.12.0）和锁定依赖，通过 `npm ci` 安装、`npm test` 测试、`npm run serve` 开发、`npm run build` 构建至 `dist-refactor/`。`npm run preview` 可在本地预览生产构建。

开发时所有 `/api/` 代理到统一 Java 后端 `127.0.0.1:8081`，去掉 `/api` 前缀。`/transfer/` 原样代理到 `127.0.0.1:8765` 的独立传输服务。生产环境需要配置相同的同源代理，并为 `/About`、`/ToolsCryption`、`/GetRandomPWD`、`/Todoist`、`/Transfer` 配置 history 回退。原用户管理页面已经退役，不参与构建。

## 信息同步

左侧导航在 todoist 后增加 `/Transfer`，嵌入同源 `/transfer/?embedded=1` 的实际传输界面。`Transfer.vue` 检查独立服务是否可用，失败可重试，离开页面取消检查并卸载界面。原有登录、文字／图片／文件上传、历史和下载由 txcBlog 仓库的 `transfer-service/` 实现，本机源码路径为 `~/ai/project/personal-tools/back-end/blog/transfer-service`，Vue 不复制存储逻辑。开发时按该目录 README 以 `--prefix /transfer --origin http://127.0.0.1:8080` 启动；预览时来源相应设置为 4173。生产需要单独发布代理和传输服务，不会随 Git 提交自动上线。

该入口已于 2026-10-28 随 v0.7.0 部署。正式 HTTP 本机端口 8789 打开的同步页会转向 `https://tools.20242233.xyz/Transfer`，其他开发／测试端口继续使用各自代理，不放宽后端来源限制。原有 todoist 与 Java 服务保持不变。

## todoist

`/Todoist` 保持紧凑任务列表：顶部 P0–P3 分段计数和刷新，中部勾选任务、展示备注及期限，底部添加输入与批量完成／删除、单选内联修改、提交记录。新增只需填名称，可独立单选 P0／P1／P2／P3，初始 P1，提交后保留选择，随名称发送 `fields.priority`；顶部查询分组不改变新增级别，名称中的 P1 等文字不作为级别解析，疑似重复确认沿用原请求级别。目标／完成标准仍由后端处理，不增加必填项；修改可改名称、优先级和备注。完成先归档为「已完成」，删除先确认再归档为「已移除」。输入不是富文本，长列表框内滚动。

打开页面或刷新调用 `GET /api/todoist/tasks`；任务含 `key`、`version`、`note`，编号只展示。提交接口仍是 `POST /api/todoist/commands`，改为 `{requestId, operation, fields?, targets?, confirmation?}`；operation 为 `add`、`edit`、`complete`、`remove`，非新增使用 `targets: [{key, version}]`。后端 [snailMai/txcBlog](https://github.com/snailMai/txcBlog) 的 `src/main/java/com/snailmai/todoist/` 直接操作两份 Markdown，不再连接 AI Todoist 会话。旧 `{input, requestId}` 页面会收到 `CLIENT_UPDATE_REQUIRED`，须前后端一起发布并刷新。

提交即返回并乐观更新，可连续提交，后端 FIFO 串行执行；明确失败回滚，结果未知不回滚、不自动重发，只按 requestId 查询。成功后读文件对账。重复名称直接失败并展示候选；疑似重复进入「待确认」，「不是重复，继续」以新 requestId 携带令牌提交，取消不写入。文件变化导致令牌过期时须重新确认。后端持久回执支持重启后查询及幂等。

`TodoistAccess.vue` 在会话检查通过后才读取任务，使用 `/transfer/api/session`、login 和 logout；CSRF 仅保存在内存。401 或 CSRF 失效时隐藏任务并检查登录，不自动重发写入；已提交后的回执查询失效仍保留结果未知。生产权限由本站 Caddy 同时保护任务查询、提交与回执，不能只部署登录界面。原工具保持公开，没有每日次数限制；输入、输出及密钥不得进入运行日志。本机 Vite 代理仅供回环开发，不代替生产鉴权链。

v0.6.0 前端于 2026-10-27 发布，todoist 页面新增「定时任务」按钮，点击弹窗可查看定时任务（周期规则、下次执行时间与倒计时）并新增、修改、删除；弹窗为内存演示数据并明确标注，不接后端、不写浏览器持久存储，刷新页面还原。沿用 2026-10-26 的新增级别单选，后端仍为 2026-10-20 的 v0.4.0 本地执行版。此次仅更新静态资源，未修改真实任务或周期脚本。任务及结果使用 Vue 文本节点，不执行 HTML，不进入运行日志。

## 持续集成

仓库根目录的 `Jenkinsfile` 仅手工触发，读取 `master` 分支，依次执行依赖安装、单元测试和生产构建，并归档 `dist-refactor/`；无定时轮询，不执行线上部署。
