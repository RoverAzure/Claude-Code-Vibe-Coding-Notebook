# 日课 · 每日所学

一个单文件的网页记事本，用来记录每天学到了什么。

- 按日期记录，日历上点哪一天就写哪一天
- 自动保存，不用点保存按钮
- 按日期筛选、按关键词搜索历史记录
- 浅色 / 深色主题，手机上也能用
- 导出 JSON 备份、导出 Markdown、导入 JSON
- 可选：接入 Supabase 后，手机和电脑之间自动同步

整个应用只有一个 `index.html`，没有构建步骤，也不依赖任何外部库。

---

## 快速开始

直接双击 `index.html`，用浏览器打开即可。

笔记保存在浏览器本地的 `localStorage` 里。**清理浏览器数据会删掉笔记**，请养成定期导出的习惯（设置 → 导出 JSON）。

---

## 放到云端，随时随地访问

`index.html` 本身是静态文件，放进任意静态网站托管服务就能得到一个网址。推荐下面几种：

### 方式一：Netlify Drop（最简单）

1. 打开 <https://app.netlify.com/drop>
2. 把这个文件夹（或 `index.html`）直接拖进页面
3. 等几秒，会得到一个 `https://xxx.netlify.app` 的网址
4. 登录后可把站点保存到自己的账号下，长期使用

之后在手机浏览器打开这个网址即可。iPhone 可以点「分享 → 添加到主屏幕」，像 App 一样使用。

### 方式二：GitHub Pages

1. 在 GitHub 新建一个仓库（免费账号需设为 Public，Pages 才能公开访问）
2. 上传 `index.html` 到仓库根目录
3. 打开仓库的 **Settings → Pages**
4. Source 选择 **Deploy from a branch**，分支选 `main`，目录选 `/ (root)`，保存
5. 一两分钟后访问 `https://你的用户名.github.io/仓库名/`

### 方式三：Vercel / Cloudflare Pages

在对应平台新建项目并连接仓库即可，静态网站无需任何配置。

> 如果国内访问 Netlify / GitHub Pages 较慢，也可以放到自己的服务器、Gitee Pages 或任意支持静态文件的空间。

---

## 多设备自动同步（可选）

默认笔记只存在当前浏览器里。如果希望在公司电脑、家里电脑、手机上看到同一份笔记，可以接入 [Supabase](https://supabase.com)（免费额度足够个人使用）。

### 配置步骤（约 5 分钟）

1. 注册并新建一个 Supabase 项目，Region 选离你近的。
2. 打开左侧 **SQL Editor**，粘贴下面的 SQL，点击 **Run**：

```sql
-- 日课：云同步数据表
create table if not exists public.rike_notes (
  space_id   text   not null,
  note_date  text   not null,
  content    text   not null default '',
  updated_at bigint not null default 0,
  primary key (space_id, note_date)
);

alter table public.rike_notes enable row level security;

drop policy if exists "rike_anon_access" on public.rike_notes;
create policy "rike_anon_access" on public.rike_notes
  for all
  to anon
  using (true)
  with check (true);

grant select, insert, update, delete on public.rike_notes to anon;
```

3. 在 **Project Settings → API** 中复制 **Project URL** 和 **anon public key**。
4. 打开日课网页，点右上角的「本地」按钮：
   - 填入 Project URL 和 anon key
   - 点「随机生成」得到空间密钥
   - 点「保存并同步」
5. 在其他设备上打开同一个网址，填入**同样**的三项，即可同步。

同步规则：同一天以最后修改的版本为准。所有日期数据会双向合并。

### 安全说明

- **空间密钥相当于密码**，请勿公开。它决定你的数据存在哪个「空间」里。
- anon key 只保存在你自己的浏览器中，不会写进网页源码。
- 这套方案适合个人学习笔记。**请勿记录密码、身份证号、银行卡等敏感信息。**

---

## 备份与迁移

在设置面板里可以：

| 操作 | 用途 |
| --- | --- |
| 导出 JSON | 完整备份，可在任意设备导入恢复 |
| 导出 Markdown | 方便阅读、打印或导入其他笔记软件 |
| 导入 JSON | 与现有笔记合并，同一天保留更新时间较新的版本 |

换电脑时：旧设备导出 JSON → 新设备打开网页 → 导入 JSON。如果配置了云同步，导入后会自动上传。

设置里的「清空所有记录」会同时清空云端，并写入一个清空标记；其他设备下次同步时也会清空，不会把旧笔记传回来。

---

## 数据存在哪里

- 笔记：浏览器 `localStorage` 的 `rike.notes.v1`
- 设置（主题、同步配置）：`rike.settings.v1`
- 云同步的清空标记：`rike.epoch.v1`

不同浏览器、不同设备之间默认互不相通。使用同一个浏览器才能看到同一份本地数据。

---

## 常见问题

**Q：关掉网页，笔记会丢吗？**
不会。输入后约 0.4 秒自动保存到浏览器本地。

**Q：手机上能用吗？**
可以。放到网上后，用手机浏览器打开即可；也可以「添加到主屏幕」。

**Q：为什么云端打开了但没有笔记？**
本地存储是按浏览器和网址隔离的，不同设备、不同网址的数据不会自动共享。需要配置上面的云同步，或手动导入备份。

**Q：先在本地 `index.html` 写了笔记，部署到网上后为什么没有？**
`file://` 打开的页面和 `https://` 网址是不同的存储空间。请在旧页面「设置 → 导出 JSON」，到新网址再「导入 JSON」；或者先配置云同步。

**Q：可以一天写多条吗？**
每天一个文本框，可以在里面分点、分段记录多件事。

---

## 技术说明

- 单文件：HTML + CSS + 原生 JavaScript
- 无前端框架、无构建、无外部 CDN 依赖
- 云同步使用 Supabase REST API（`fetch` 直连，无 SDK）
- 字体使用系统字体，离线也能正常显示
