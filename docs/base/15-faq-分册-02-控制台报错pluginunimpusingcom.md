> 所属主文档：[15-faq.md](15-faq.md) ｜ 分卷 2/2 ｜ 类型：分卷附件

## 5. 控制台报错 `[plugin:uni:mp-using-component] Unexpected token S in JSON at position 208`。

控制台报错如下：
![alt text](./assets/15-6.png)

原因是 `uni-pages` 这个插件最新版本 `0.2.22` 有问题，需要回退到 `0.2.20`。

![alt text](./assets/15-5.png)

执行如下命令即可：

```
pnpm add @uni-helper/vite-plugin-uni-pages@0.2.20
```

> 因为 `unibest` 在 `2.3.0（含）` 之前没有把 `pnpm-lock.yaml` 加入到版本管理，导致小版还是有细微差别。
>
> 在 `2.4.0` 开始已经加入，不会再出现这个问题。


## 6.不会 TypeScript 怎么办

不管个人还是团队、产品还是项目，从长远看建议学 TypeScript：大部分框架、库、插件都用 TypeScript 开发。

实际项目里可能有各种原因必须用传统 JavaScript 开发，这时在 `tsconfig.json` 里把 `allowJs` 设为 `true` 即可，框架原有的 TypeScript 代码不受影响，项目里也能用 JavaScript 写代码。


## 7.微信小程序 `INVALID_LOGIN`

微信小程序开发进入登录页时，可能导致如下问题：

```text
{errMsg: "navigateTo:fail Error: INVALID_LOGIN,
access_token expired [20250103 17:08:03][touristappid]"}
```

> 解答：游客模式会出现该错误，微信扫码登录一下就可以了。
