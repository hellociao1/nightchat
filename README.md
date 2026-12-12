# 夜话 · 轻聊天室

一个纯前端的双人 / 小群聊天室。网页托管在 GitHub Pages，**聊天记录一条都不存在 GitHub 上**，全部放在 Supabase 的 Postgres 数据库里。

## 它做了什么

- 昵称 + 房间号进入，两个人填相同的地址、key、房间号就能互通
- 手机 / 平板 / 电脑自适应，深色界面，安全区适配
- 每 3 秒增量拉取新消息，切到后台自动暂停，回到前台立即补拉
- 消息按天分隔、同一人 5 分钟内合并头像、气泡左右分栏
- 发送中状态、失败自动回填输入框并提示原因
- 所有连接参数只存在浏览器 localStorage，**不写进仓库**，仓库里没有任何密钥
- 支持“仅本机”模式，不联网也能当本地记事板用

## 目录

```
index.html                  整个应用，单文件，无构建、无依赖
.github/workflows/pages.yml 自动发布到 GitHub Pages
```

## 一、准备存储（Supabase）

1. 打开 https://supabase.com ，注册并新建一个项目（免费额度足够两个人用很久）。
2. 左侧 **SQL Editor** → New query，粘贴执行：

```sql
create table if not exists public.messages (
  id uuid primary key default gen_random_uuid(),
  room text not null,
  sender text not null,
  content text not null,
  created_at timestamptz not null default now()
);

create index if not exists messages_room_time_idx
  on public.messages (room, created_at desc);

alter table public.messages enable row level security;

create policy "read messages" on public.messages
  for select using (true);

create policy "write messages" on public.messages
  for insert with check (true);
```

3. 左侧 **Project Settings → API**，复制两个值：
   - `Project URL`，形如 `https://abcdefgh.supabase.co`
   - `anon` `public` key，形如 `eyJhbGciOi...`

> 这两个值会出现在浏览器里，本来就是给前端用的公开凭据，但请**不要**把 `service_role` key 放到网页里——那个能绕过所有权限。

## 二、发布到 GitHub Pages

### 方式 A：自动发布（仓库里已经带了 workflow）

1. 把仓库推到 GitHub，默认分支为 `main`。
2. 打开仓库 **Settings → Pages**，把 **Source** 改成 **GitHub Actions**。
3. 打开 **Actions** 标签，等 `Deploy to GitHub Pages` 跑完。
4. 访问 `https://<你的用户名>.github.io/<仓库名>/`。

### 方式 B：从分支直接发布

1. **Settings → Pages → Source** 选 **Deploy from a branch**。
2. 分支选 `main`，目录选 `/ (root)`，保存。
3. 等 1～2 分钟，同样访问上面的地址。

## 三、开始聊天

1. 打开页面，右上角 ⚙ 打开连接设置。
2. 填昵称（两个人要**不一样**，否则所有消息都会显示成自己发的）。
3. 填房间号，中文、字母、数字、下划线、短横线都可以，**两个人必须一致**。
4. 粘贴 Supabase 的 Project URL 和 anon key。
5. 保存并连接，状态点变绿就是通了。

对方只要用同一个网址、同样的三项配置，就能看到同一间房的消息。

## 四、想换存储平台

`index.html` 里的 `fetchCloud()` 和 `postCloud()` 是唯一两个和存储打交道的地方，都是普通 REST 调用。换成别的后端，只改这两处即可：

- **LeanCloud 国内节点**：国内速度更好，REST 接口为 `https://<前8位appId>.api.lncldglobal.com/1.1/classes/Message`，请求头加 `X-LC-Id`、`X-LC-Key`。
- **Cloudflare D1 / Workers**：自己写一个 `/messages` 接口，读写都走它。
- **Firebase Realtime Database**：走 `*.firebaseio.com/<room>.json`，国内访问不稳定。

## 五、注意

- anon key 是公开的，拿到网页的人理论上可以往你的表里写数据。房间号请用难猜的组合，别用 `test`、`123` 这种。
- 免费版 Supabase 项目长时间无访问会被暂停，去后台点一下恢复即可，数据不会丢。
- 这个页面没有做端到端加密，敏感内容别往里发。真要私密，就在发送前自己加密，或者换成有鉴权的后端。
- 消息正文里只做纯文本渲染，不会执行 HTML，也不加载外部图片，避免 XSS 和图片跟踪。

## 许可

自己用，随便改。