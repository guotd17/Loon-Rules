# loon-rules

Loon 自定义规则（远程规则 .lsr）托管库。

| 文件 | 内容 | 配套 Policy |
| --- | --- | --- |
| email.lsr | office365 / outlook / live / hotmail | 香港时延优选 |
| media.lsr | tv.ash.yt（AshNet 视频） | 新国时延优选 |
| direct.lsr | bilibili / tencent-cloud / ntp / gdmf / static01 / DEST-PORT 123 | DIRECT |

用法：在 Loon「配置 → default.lcf → 远程规则」中分别添加，Policy 按上表选择。
国内建议用 jsDelivr 地址：
`https://cdn.jsdelivr.net/gh/<用户名>/<仓库名>@main/email.lsr`
