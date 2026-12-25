# Loon-Rules

Loon 自定义远程规则（.lsr）托管库，供 Loon 以 Raw 链接订阅引用。

## 文件说明

| 文件 | 用途 | 添加为远程规则时的 Policy |
| --- | --- | --- |
| `direct.lsr` | 直连补丁：国内域名直连，避免漏进兜底后备策略走代理。含 bilibili、tencent-cloud、ntp、Apple gdmf、机场订阅域名 static01.flowaccess.org、彩云天气、小红书、微信、和风天气、网易邮箱，以及 hub.kelee.one（插件/配置更新直连） | `DIRECT` |
| `email.lsr` | 邮件：office365 / outlook / live / hotmail 固定走香港，避免兜底策略地区漂移 | `香港时延优选` |
| `media.lsr` | 流媒体：tv.ash.yt（AshNet 视频） | `新国时延优选` |

## 用法

在 Loon「配置 → 当前配置 → 远程规则」中分别添加下表 Raw 链接，Policy 按上表选择：

- `https://raw.githubusercontent.com/guotd17/Loon-Rules/main/direct.lsr`
- `https://raw.githubusercontent.com/guotd17/Loon-Rules/main/email.lsr`
- `https://raw.githubusercontent.com/guotd17/Loon-Rules/main/media.lsr`

修改规则文件后，在 Loon 里更新对应远程规则即可生效（GitHub Raw 有几分钟缓存）。更新远程规则不占机场节点订阅拉取次数。

## 维护规范

- 新增/修改规则文件时，同步更新本 README 的文件说明表（文件名、用途、Policy）。
- 规则文件内保留头部注释，写明用途和应选 Policy；每行规则自带 Policy，与订阅时所选保持一致。
- 本仓库为公开仓库：禁止放入订阅链接、token、cookie、密码等任何敏感信息。
