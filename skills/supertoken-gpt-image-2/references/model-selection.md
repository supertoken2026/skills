# GPT Image 2 / 2.5 / 2.6 模型选择

核对日期：2026-12-03。新任务一律优先使用 2.6 系列：默认模型为 `gpt-image-2.6-flare`，质量优先时选 `gpt-image-2.6-sunburst`；两者的 `-count` 配对变体同样受支持。

> **不要使用裸版本名。** `gpt-image-2.6` 与 `gpt-image-2.5` 不是有效模型 ID，该渠道不开放裸版本名，调用会返回 `model_not_found`。必须使用带变体后缀的完整 ID；CLI 会在发请求前拒绝裸名。2.0 / 2.5 仅作为兼容入口保留，用于复现既有流程，不再作为新任务默认，升级后仍可显式指定。以下 ID 已在 SuperToken 的实时 `GET /v1/models` 中确认：`gpt-image-2`、`gpt-image-2.5-flare`、`gpt-image-2.5-sunburst`、`gpt-image-2.6-flare`、`gpt-image-2.6-sunburst` 及各自的 `-count` 配对变体。Skill 名称继续使用 `supertoken-gpt-image-2`，原安装和升级命令保持有效。

## 选择依据

OpenAI 将 2.6 Flare 定位为最新的快速生成模型，将 2.6 Sunburst 定位为最新的精细编辑模型。结合这一定位，本 Skill 建议：

- Flare（默认）：日常文章配图、概念草稿、需要反复比较的视觉方案。没有明确偏好时使用 `gpt-image-2.6-flare`。
- Sunburst：产品主图、细密材质、需要保留主体细节的局部修改，以及以最终画质为优先的交付。显式传 `--model gpt-image-2.6-sunburst`，并预留更长等待时间。
- 2.5 / 2.0：`gpt-image-2.5-flare`、`gpt-image-2.5-sunburst`、`gpt-image-2` 在实时列表中仍可用，供已有流程复现或结果对照；新任务默认走 2.6。

这些场景是选型建议，不保证某个模型在每张图上都更快或更好。模型与 `--quality` 是两个独立设置：CLI 默认 `low`，成品可显式用 `high`。用户已指定模型或参数时按其要求执行，不因错误自动切换模型或重发 POST。

## 渠道与能力边界

- 先以当前 Token 的 `models` 输出确认权限。模型可见只代表可请求的名称，不代表全部端点和参数已经验证。
- 通过 `POST /v1/images/generations` 同步生图、`POST /v1/images/edits` 同步编辑；`--model` 原样传递完整 ID，不把 2.6 改写成旧版、2.5 或 Adobe 别名。
- 上游两个 2.6 模型都支持图片输入和编辑。SuperToken 编辑、多图和异步功能仍受具体渠道约束；2.5 的测试结果见[验证记录](https://github.com/supertoken2026/skills/blob/main/docs/validation/2026-09-21-image-2.5.md)。
- 上游文档提到 complexity setting、markup-guided edits、SVG output 与 animated GIF output；这些能力不等于当前 SuperToken 渠道已经支持，未经实时文档或实际响应确认前不要作为默认参数发送。
- 已验证的质量档位是 `low`、`medium`、`high`、`xhigh`、`max`、`auto`。这些不等于所有 SuperToken 渠道都支持；先使用已验证参数，额外档位按渠道文档与实际响应确认。
- 上游计费、速度百分比和参数范围不直接当作 SuperToken 的价格、时延承诺或完整兼容性结论。
- 每个主要模型都有配对的 `-count` 变体，详见下方「`-count` 配对变体」。它们保留兼容入口，仅在用户指定且实时列表存在时调用，不计入上面的主要型号。
- 生成与编辑 POST 不自动重试。请求失败或超时后先确认结果，避免重复提交和重复计费。

## `-count` 配对变体

实时列表确认：每个主要图片模型都有一个配对的 `-count` 变体，规则仍然存在；但命名不完全对称——2.0 是同名加后缀，2.5 / 2.6 的 count 变体带 `adobe-` 前缀。

| 主模型 | 配对 `-count` 变体 | 命名 |
| --- | --- | --- |
| `gpt-image-2` | `gpt-image-2-count` | 同名加后缀 |
| `gpt-image-2.5-flare` | `adobe-gpt-image-2.5-flare-count` | 带 `adobe-` 前缀 |
| `gpt-image-2.5-sunburst` | `adobe-gpt-image-2.5-sunburst-count` | 带 `adobe-` 前缀 |
| `gpt-image-2.6-flare` | `adobe-gpt-image-2.6-flare-count` | 带 `adobe-` 前缀 |
| `gpt-image-2.6-sunburst` | `adobe-gpt-image-2.6-sunburst-count` | 带 `adobe-` 前缀 |

这些变体与同步端点 `POST /v1/images/generations`、`POST /v1/images/edits` 共用同一套参数（`n`、`size`、`quality`、`output_format`）。当前 CLI 只对 `gpt-image-2-count` 强制 `--n 1`；其他 `-count` 变体的多图限制以实际渠道响应为准，不要仅从名称推断。不要从主模型的尺寸规则推断 `-count` 变体的画幅范围。

## 资料来源

读取了以下模型页与渠道文档：

- [OpenAI：GPT Image 2.6 Flare](https://developers.openai.com/api/docs/models/gpt-image-2.6-flare)：Latest / Fast image generation，文本与图像输入、图像输出，`/v1/images/generations` 与 `/v1/images/edits`。
- [OpenAI：GPT Image 2.6 Sunburst](https://developers.openai.com/api/docs/models/gpt-image-2.6-sunburst)：Latest / Detailed image editing，同样的输入、输出与端点。
- [SuperToken 图片 API](https://docs.supertoken.cc/api/image/) 与 [GPT Image 概览](https://docs.supertoken.cc/api/gpt-image-2-new)：端点、鉴权及“模型以实际列表为准”的约定。核对时静态页面尚未列出 2.6，因此模型 ID 使用实时查询结果。

## English

Never use a bare version name: `gpt-image-2.6` and `gpt-image-2.5` are not valid model IDs, and the channel returns `model_not_found`. Always pass a complete variant ID; the CLI rejects bare names before sending a request.

Use `gpt-image-2.6-flare` by default for everyday images and quick iteration. Choose `gpt-image-2.6-sunburst` for precision edits, detailed product artwork, or final assets where a longer wait is acceptable. Keep 2.5 and 2.0 available for existing workflows and result comparison. These are routing recommendations based on the model pages above, not a guarantee for every image.

Keep the exact model ID and honor user choices. Check account access with `models`. Upstream editing, quality levels, complexity settings, pricing, and speed claims do not establish SuperToken channel compatibility or pricing. Model and quality are independent; the CLI defaults to `low`, with `high` available explicitly for final work. Do not automatically switch models or retry a creation POST after failure.
