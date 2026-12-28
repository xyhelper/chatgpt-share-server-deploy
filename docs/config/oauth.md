# OAUTH


配置环境变量或在 config.yaml 中配置

```yaml
OAUTH_URL: https://xxxxx.xxx.com/oauth
```

当该值被配置后，用户登陆时将向该地址 POST 以下数据

```
usertoken: 用户Token
carid: 车牌号
```

其实更准确地是，用户登陆界面 post 或 get 接收到的所有数据都将被 POST 转发到该地址
(登陆表单里除上面两项外还包括 `resptype` 等字段)。

不配置 `OAUTH_URL` 时，它会回落到 `http://127.0.0.1:<PORT>/auth/oauth`，也就是由服务自身
的演示接口校验用户：从本地 `chatgpt_user` 表里按 `userToken` 查找未过期记录，因此
**默认情况下用户 Token 需要在后台「用户管理」里先添加**。

## 允许用户登陆接口应返回的数据

```json
{
  "code": 1,
  "msg": "登陆失败时的提示信息",
  "expireTime": "2026-10-01 12:00:00",
  "carid": "车牌号",
  "usertoken": "覆盖用的用户Token"
}
```

| 字段 | 是否必需 | 说明 |
| - | - | - |
| `code` | 必需 | `1` 表示允许登陆，其他值表示不允许登陆 |
| `msg` | 可选 | 登陆失败时的提示信息，`code` 不为 `1` 时展示给用户 |
| `expireTime` | 可选 | 用户 Token 的过期时间，写入会话，用于前端提示 |
| `carid` | 可选 | 返回非空时会**覆盖**请求中的车牌号 |
| `usertoken` | 可选 | 返回非空时会**覆盖**请求中的用户 Token |
| `isPlus` | 可选 | 是否 Plus 用户，演示接口会返回；`Token` 流程会写入 session，开启自动补建时也会写入本地用户记录 |

> **提示**
> `/auth/login`、`/auth/logintoken`、`/auth/login/token` 等接口都会把上面这份约定用于
> 请求中的 `OAUTH_URL`，其中带 `resptype=json` 的接口在失败时返回 `{"code":0,"msg":"..."}`
> 而不是渲染错误页。

仓库内自带的演示实现见 `auth/oauth.go` 的 `Oauth` 与 `OauthFree`，可以直接参照它对接
自己的用户系统。

## 自动补建本地用户（可选）

默认关闭。自定义 OAuth 只负责登录校验时，用户通常不会出现在本地 `chatgpt_user` 表，
管理后台也就无法为其单独设置额度或 `allowModel`。开启：

```yaml
OAUTH_AUTO_CREATE_USER: true
```

登录成功后，服务端用最终生效的 `usertoken` 查本地 `chatgpt_user`：

- 已存在且是 OAuth 自动补建用户（`remark` 以 `OAuth 自动创建` 开头）：同步更新 `expireTime`；
- 已存在但为管理员手工创建的用户：不改动；
- 不存在则补建一行：`allowModel=all`，额度字段留空（使用全局默认额度），
  `remark` 标记为 `OAuth 自动创建`；
- `expireTime` 优先取 OAuth 返回的 `expireTime`，未返回或无法解析时按
  `SESSION_MAX_AGE` 计算；
- `isPlus` 取 OAuth 返回的 `isPlus`。

自动补建用户的到期时间会随后续 OAuth 登录同步更新；管理员手工创建的用户以及额度、
模型白名单、`isPlus` 等字段不会被覆盖。管理员如果把自动补建行的 `remark` 改写到
不再以 `OAuth 自动创建` 开头，该行后续不再自动同步。补建/同步失败只记录告警，
不影响登录。

> **提示**
> 本地已过期但 OAuth 端已续期的自动补建用户，下次 OAuth 登录成功时会自动恢复，
> 无需手工改库。
> 如果 `OAUTH_URL` 指向本机 `/auth/oauth`（默认配置），本地过期会先被拦截，
> 需要在管理后台手动延长到期时间。

> **注意**
> 如果 `OAUTH_URL` 指向内置 `/auth/oauthfree`（任意 6–50 位字母数字 token 都能登录），
> 不要开启此开关，否则每个新 token 都会创建一条用户记录。
