# 2FA 验证码

单文件、纯前端的 TOTP 验证码页。输入 Base32 密钥或 `otpauth://` 链接，浏览器本地算码。

没有后端，没有数据库，不写 localStorage，不发送网络请求。密钥只存在于当前页面内存，刷新或点「清除」即消失。

## 本地打开

- 直接双击 `index.html`（Chrome / Edge 可用）
- 或者起一个本地静态服务：

```bash
python -m http.server 8000
```

然后打开 `http://localhost:8000`。

> 必须用 HTTPS 或 localhost 访问。普通 HTTP 的局域网 IP 不属于安全上下文，浏览器会禁用 WebCrypto，页面无法算码。

## 部署

把 `index.html` 上传到任意静态托管即可，不需要 Node、PHP 或数据库：

- Cloudflare Pages：新建项目，上传这个文件夹
- Vercel / Netlify：拖拽文件夹，或连 Git 仓库
- GitHub Pages：把 `index.html` 放到仓库根目录，开启 Pages
- 自有 Nginx：把文件放到 `/var/www/2fa/`，root 指向该目录

## 功能

- Base32 密钥，或 TOTP 的 `otpauth://` 链接
- SHA1 / SHA256 / SHA512
- 6 位或 8 位，周期 1-300 秒
- 倒计时、复制、清除
- 深色模式、手机适配

## 注意

- 服务器不要添加禁止 inline script/style 的 CSP 响应头；页面已经用 meta CSP 限制外链，再加冲突的头会导致脚本不执行。
- 不要添加第三方统计、广告或其它脚本；既会破坏 CSP，也可能读到输入框里的密钥。
- 重要账号仍建议保留手机验证器作为备份，网页只作为临时或辅助取码工具。
- 页面没有账号体系，谁打开都能用；不要在不可信的部署上输入长期密钥。
