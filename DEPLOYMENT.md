# AI 题库 · 部署、PWA 与云同步说明

## 当前 Supabase 配置状态（已配置）

- **Project URL**：`https://mlspmwilevcdkkdeenzk.supabase.co`
- **公开 key**：已写入 `supabase-config.js`（Publishable key，不是 service_role）
- `public.user_data` 表、3 条 RLS 策略和 `updated_at` 触发器已创建并核对。
- Auth：Email 登录已启用、允许新用户注册、**Confirm email 已关闭**。
- **正式访问地址**：`https://tim-duvet.github.io/ai-quiz-platform/`
- **托管**：GitHub Pages（main 分支 / root，HTTPS），源码仓库 `https://github.com/Tim-Duvet/ai-quiz-platform`
- URL Configuration：Site URL 为 `https://tim-duvet.github.io/ai-quiz-platform/`；Redirect URLs 已加 `https://tim-duvet.github.io/ai-quiz-platform/**`，并保留本地开发用的两个 localhost 地址。
- 备用 Vercel 部署：`https://ai-quiz-platform-blush-kappa.vercel.app/`（部署成功，但当前网络 DNS 无法解析 `*.vercel.app`，不建议作为主地址）。

## 1. 交付文件

把下面这些文件放在同一个站点目录中一起部署：

```text
index.html                   主应用，HTML/CSS/JS 单文件内联
manifest.json               PWA 清单
sw.js                       Service Worker 离线缓存
supabase-config.js           Supabase 公开配置（Project URL + anon public key）
icons/icon-192.png          PWA 图标
icons/icon-512.png          PWA 图标
icons/icon-maskable-512.png maskable 图标
icons/apple-touch-icon.png  iOS 主屏幕图标
icons/favicon-64.png        favicon
supabase-schema.sql         建表 SQL（只在 Supabase SQL Editor 用）
DEPLOYMENT.md               本说明
```

可选项：`work/` 目录是开发源码、题库数据和测试脚本，不需要上传。`supabase-schema.sql` 与 `DEPLOYMENT.md` 也不需要上传到站点。

把 `index.html` 放在站点根目录即可。所有资源引用都是相对路径，所以部署在根路径或子路径下都能工作。

## 2. 启用 Supabase 登录和云同步（一次性配置）

1. 在 Supabase 创建项目，进入 **Project Settings → API**，复制：
   - **Project URL**
   - **anon public key**，或新版 API Keys 页面里的 **Publishable key**（只复制这个公开 key；不要复制 secret / service_role）
2. 在 **Authentication → Providers → Email** 中开启 Email/Password。
3. 在 **SQL Editor** 运行 [supabase-schema.sql](supabase-schema.sql)：创建 `user_data` 表、开启 RLS、添加行级安全策略、添加自动更新 `updated_at` 的触发器。
4. 在 **Authentication → URL Configuration** 中：
   - **Site URL**：填写部署后的网站 URL，例如 `https://ai-quiz.pages.dev/`
   - **Redirect URLs**：添加 `https://ai-quiz.pages.dev/**`；本地开发再加 `http://localhost:5173/**`。
5. 把 Project URL 和公开 key（anon public key 或 Publishable key）填入站点根目录的 [supabase-config.js](supabase-config.js)：

```js
window.AIQUIZ_SUPABASE = {
  url: 'https://YOUR-PROJECT.supabase.co',
  anonKey: 'YOUR-ANON-PUBLIC-KEY'
};
```

6. 重新部署站点。**绝对不要**把 `service_role` key 或数据库密码写进前端、配置文件或 Git 仓库。

安全说明：anon key 本来就公开在前端，真正的权限边界是 RLS。`supabase-schema.sql` 只允许 authenticated 用户 SELECT / INSERT / UPDATE 自己 `user_id` 对应的行；没有 DELETE 策略。

> 如果用邮箱确认：注册后可到邮箱点击确认邮件再登录。如果在 Authentication 关闭 Confirm email，注册后会直接登录。

## 3. 本地预览

Service Worker 和登录云同步需要 HTTP(S) 环境，不能直接用 `file://` 验证 PWA。请在本目录打开终端执行例如：

```powershell
python -m http.server 5173
```

浏览器打开 `http://localhost:5173/`。`file://` 下仍可本地刷题/考试，但不会注册 Service Worker，也不是 PWA 的验证方式。

## 4. 部署到静态托管

以下平台都有免费套餐，部署后使用默认域名即可，**不强制购买域名**。

### Cloudflare Pages（推荐，支持目录拖拽）

1. 登录 Cloudflare Dashboard → **Workers & Pages** → **Create** → **Pages** → **Upload assets**。
2. 给项目起名，选择包含 `index.html`、`manifest.json`、`sw.js`、`supabase-config.js`、`icons/` 的文件夹并上传。
3. Deploy 后得到 `https://<项目名>.pages.dev`。
4. 在 Supabase URL Configuration 把该地址填入 Site URL / Redirect URLs 并保存。

无需构建命令、无需 Node 服务端。

### Netlify（支持目录拖拽）

1. 打开 Netlify 的 **Sites → Add new site → Deploy manually**，或直接访问 Netlify Drop。
2. 把整个站点文件夹拖进上传区域。
3. 得到 `https://<站点名>.netlify.app`，在 Supabase 中追加该地址。

### Vercel

网页端 Vercel 通常通过 Git 仓库导入；也可以使用 CLI 从本地文件夹部署：

```powershell
npx vercel deploy --prod
```

框架预设选 Other/Static，Build command 留空，Output directory 用 `.`（或站点根目录）。部署后得到 `https://<项目名>.vercel.app`，在 Supabase 中追加该地址。

### 免费额度与国内访问提醒

- 本项目是纯静态文件，资源总量很小；正常个人使用量在托管平台免费额度内通常可 0 成本运行。免费额度、带宽和构建次数以各平台当时的官网政策为准。
- 如果免费额度耗尽，可以升级、换另一个静态托管、或换用自有服务器；静态文件本身很容易迁移。
- `*.pages.dev`、`*.vercel.app`、`*.netlify.app` 在中国大陆部分网络上的访问速度和稳定性不保证。可绑定自己的域名（仍是免费额度内）或改用国内可访问的静态托管/CDN；面向大陆正式服务的国内托管通常需要 ICP 备案。
- Supabase 免费项目可能因长期不活跃而被暂停，登录 Supabase 控制台可恢复；免费数据库/带宽额度以 Supabase 官网为准。

## 5. 验证 PWA 可安装与离线可用

部署到 HTTPS 或本地 `http://localhost` 后：

1. 用 Chrome/Edge 打开网站，等待几秒让 Service Worker 完成安装。
2. **DevTools → Application → Manifest**：能读取应用名、主题色、图标，Manifest 无错误。
3. **Application → Service Workers**：`sw.js` 状态为 activated and running；Storage → Cache Storage 中可见缓存 `ai-quiz-shell-v1`，含 `index.html`、`manifest.json`、`supabase-config.js` 和图标。
4. 地址栏会出现“安装应用”图标，或浏览器菜单出现 **安装应用 / Install app**。安装后以独立窗口从 `start_url` 打开。
5. 手机 Chrome：菜单 **安装应用 / 添加到主屏幕**；iPhone Safari：分享 → **添加到主屏幕**。
6. **离线测试**：先在线打开一次并等 Service Worker 激活；DevTools → Network 选 Offline（或开飞行模式）→ 刷新页面。页面应能从缓存打开，题库列表、练习、考试等本地功能可用。云同步暂停，联网后自动尝试补传。
7. 本项目的自动化验证结果：Edge 的 `Page.getInstallabilityErrors` 返回空数组；Service Worker active；断网重载后能用缓存进入题库详情并进入考试页。

### 修改部署内容后的缓存更新

- `index.html` 导航请求使用 network-first，联网时会取最新版。
- `supabase-config.js` 和 `manifest.json` 也采用 network-first；修改配置后联网刷新会生效，离线才回退缓存。
- 改了其它静态资源或希望强制清理旧缓存时，把 `sw.js` 顶部的 `CACHE_NAME` 从 `ai-quiz-shell-v1` 改成 `ai-quiz-shell-v2`（以后顺延），重新部署即可。

## 6. 安卓 APK（已生成，PWABuilder 方案 A）

- **APK**：`https://tim-duvet.github.io/ai-quiz-platform/downloads/ai-quiz-platform-v1.0.0.apk`
- **AAB**：`https://tim-duvet.github.io/ai-quiz-platform/downloads/ai-quiz-platform-v1.0.0.aab`
- **包名**：`io.github.tim_duvet.twa`
- **版本**：versionName `1.0.0.0` / versionCode `1`
- **SDK**：minSdk 24 / targetSdk 36
- **APK SHA-256**：`1a6fc7953ca1497eb267997ce15890d192a4915850002d54231fb9181a3a5647`
- **AAB SHA-256**：`daad28ad70b65ead7a925226049ec675f99199088b3f3b22655cf47f4d5fabe5`
- **TWA Host**：`tim-duvet.github.io`，Start URL：`/ai-quiz-platform/index.html`
- **签名**：PWABuilder 新建 Android keystore；签名证书 SHA-256  
  `02:50:E4:BA:48:27:6D:F5:E3:18:95:C1:8E:B8:87:2A:40:1D:22:68:01:D4:44:70:10:12:ED:1B:CE:98:68:9A`
- **签名方案**：APK signatures v1 / v2 / v3 均通过，证书 subject 为 `CN=AI Quiz Admin, OU=Engineering, O=AI Quiz, C=CN`
- **Digital Asset Links**：已部署到域名根路径  
  `https://tim-duvet.github.io/.well-known/assetlinks.json`，返回 `application/json`，无重定向，指纹与 APK 证书一致。
- **签名密钥备份（本地、保密）**：`work/ai_quiz/android_build/signing.keystore` 和 `work/ai_quiz/android_build/signing-key-info.txt`。**不要上传到公开仓库**；更新版本必须继续使用同一个 keystore。

安装：在安卓手机浏览器打开 APK 链接下载，允许“安装未知应用”后安装。首次打开会通过 Chrome 的 Trusted Web Activity 加载已部署 PWA；如果手机上只有不支持的浏览器，会按设置回退到 Custom Tab。上架 Google Play 可使用已签名的 AAB（还需要 Google Play 开发者账号）。

后续更新：在 PWABuilder 重新打包时选 Android → Google Play → Signing key 选 `Use mine`，上传 `signing.keystore` 并填写 `signing-key-info.txt` 中的 alias/密码；同时提高 versionCode。

## 7. 跨端使用路径

- **手机端**：用手机浏览器打开部署后的 URL → 登录 → “添加到主屏幕”；之后从主屏幕图标以 standalone 模式打开。
- **另一台电脑**：同一 URL → 顶部“登录同步” → 同一邮箱登录 → 自动拉取或按提示选择云端 / 本机版本。
- **未登录访客 / 他人**：可以打开 URL 直接本地使用；点“注册新账号”会有自己的账号和独立 `user_data` 行。RLS 保证看不到你的云端数据。
- **同一账号多设备**：本机修改 1.2 秒 debounce 后上传；离线时先存 localStorage，联网后自动补传。发现云端 `updated_at` 变化会弹窗让你选择“用云端覆盖本机”或“用本机覆盖云端”，不会静默覆盖。
- **注意**：访客的本地数据属于浏览器，不属于账号；退出登录不会清除本机数据。公共电脑使用后请在自己的设备退出，并考虑清理浏览器站点数据。

## 8. 快速使用顺序

1. 在 Supabase 运行 [supabase-schema.sql](supabase-schema.sql)，开启 Email 登录，填写 [supabase-config.js](supabase-config.js)。
2. 部署整个站点目录，用 https 域名打开。
3. 登录/注册 → 首次上传或拉取 → 开始本地刷题、考试；手机可安装为 PWA。
