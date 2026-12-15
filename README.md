# ltxlib-pass-share

公开分享 `https://ltxlib.dpdns.org/` 的 `ltx_pass` 通行证，供有需要的人直接使用。

通行证由私有仓库 `tinypinglite/ltxlib-pass-auto` 中的 GitHub Actions 定时获取、校验后自动更新到本仓库。

## 文件

- `ltx_pass.json`：推荐使用，包含通行证和过期时间等元信息。
- `ltx_pass.txt`：仅包含 `ltx_pass` 裸值。

示例 `ltx_pass.json`：

```json
{
  "schema_version": 1,
  "ltx_pass": "<24位hex>.<13位到期毫秒>.<43位base64url签名>",
  "expires_at": "2026-12-23T01:48:04+00:00",
  "expires_at_ms": 1797385684000,
  "updated_at": "2026-12-16T02:45:00+00:00",
  "verified": true
}
```

## 获取

```bash
LTX_PASS="$(curl -fsSL https://raw.githubusercontent.com/tinypinglite/ltxlib-pass-share/main/ltx_pass.txt)"
```

或获取带元信息的 JSON：

```bash
curl -fsSL https://raw.githubusercontent.com/tinypinglite/ltxlib-pass-share/main/ltx_pass.json
```

> `raw.githubusercontent.com` 有 CDN 缓存，文件更新后可能需要几分钟才生效。

## 使用

把值作为 `Cookie` 发送：

```http
Cookie: ltx_pass=<ltx_pass>
```

```bash
curl -H "Cookie: ltx_pass=${LTX_PASS}" https://ltxlib.dpdns.org/
```

## 更新机制

- 由私有仓库 `tinypinglite/ltxlib-pass-auto` 中的 GitHub Actions 每 2 天定时获取一次，也支持手动触发。
- 只有通过站点握手校验（`verified=true`）且未过期的通行证才会写入本仓库；获取失败时保留上一次的文件。
- 通行证有效期约 7 天，站点也可能提前作废。
- 文件使用 UTC 时间记录 `updated_at` 和 `expires_at`。

## 注意

- 这是一个公开共享的 Bearer 凭证，任何人都可以读取和使用。
- 请勿用于滥用或高频请求；站点可能因此提前作废通行证或限制访问。
- 本项目不保证通行证始终有效或可用，请根据 `expires_at` 自行判断。
