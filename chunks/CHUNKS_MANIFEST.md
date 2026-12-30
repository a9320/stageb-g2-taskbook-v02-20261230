# CHUNKS_MANIFEST · givegpt.rar · base64 分块（3 块）

**目标文件**：`givegpt.rar`，12348 字节，SHA-256 `849915f4a017b822e90a8909ec2ac0c9a66f9073b1023d86a14a0fb6c5049eea`。
**拼法**：按 part01 → part03 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 16464 个字符的 base64 串；`base64.b64decode(...)` 后应为 12348 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `b9ed6da2a464f39fb059034ab13b1854a6c83ec07318a2ed95f5cac63645976d` | 6000 | `a2db8ed257989a4db55750865ce2b596f807d8d5efb9b559cb7c1cdf5db7d14c` |
| `part02.txt` | 8000 | `65b5a92244b4afec43ffe87c9c44ffe64dd8d39bdd1a914e1367ee4ea270b830` | 6000 | `70deb5be68b2f7a3303084050387525c360de5a66ae10516d5432e2e7aeed3b6` |
| `part03.txt` | 464 | `493b23d420ff7085b058a4f9c6328a9d8c3bc61ee9aac94dbd50ca36f43dd0be` | 348 | `7e4dc055184ead1a9513918bd79416a1637c49021ede625ab27ce88c14b2a0f2` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "b9ed6da2a464f39fb059034ab13b1854a6c83ec07318a2ed95f5cac63645976d", "decoded_bytes": 6000, "decoded_sha256": "a2db8ed257989a4db55750865ce2b596f807d8d5efb9b559cb7c1cdf5db7d14c"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "65b5a92244b4afec43ffe87c9c44ffe64dd8d39bdd1a914e1367ee4ea270b830", "decoded_bytes": 6000, "decoded_sha256": "70deb5be68b2f7a3303084050387525c360de5a66ae10516d5432e2e7aeed3b6"}, {"part": "part03.txt", "chars": 464, "text_sha256": "493b23d420ff7085b058a4f9c6328a9d8c3bc61ee9aac94dbd50ca36f43dd0be", "decoded_bytes": 348, "decoded_sha256": "7e4dc055184ead1a9513918bd79416a1637c49021ede625ab27ce88c14b2a0f2"}]
```

