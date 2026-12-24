# betaer Projects & Domains

betaer 的公开项目与域名主页，使用纯静态 HTML、CSS 和 JSON-LD 构建。

[访问主页](https://betaer.github.io/) | [AI Signal Guard](https://betaer.github.io/AiSignalGuard/) | [Password Generator](https://betaer.github.io/password-generator/) | [2FA 动态验证码](https://betaer.github.io/2fa/) | [LuCat 撸猫](https://betaer.github.io/lucat/zh-Hans/)

## 页面内容

- AI Signal Guard：网络、浏览器隐私与环境一致性检测。
- Password Generator：浏览器本地密码、记忆短语与 PIN 生成。
- [2FA](https://github.com/betaer/2fa) 在浏览器本地生成动态验证码。Pages 发布时从 main 同步单文件版到 `/2fa/`。
- LuCat 撸猫：Apple Watch 撸猫计时、每只猫的陪伴记录与体重趋势。
- Domain Portfolio：betaer 管理的域名名称与含义。

## 本地预览

```bash
python3 -m http.server 8765 --bind 127.0.0.1
```

打开 `http://127.0.0.1:8765/`。

## 验证

```bash
node --test tests/*.test.mjs
```

测试覆盖根页面 SEO、JSON-LD、项目链接、域名列表、抓取文件和社交图片尺寸。
