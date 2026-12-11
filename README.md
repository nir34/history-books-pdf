# History Books PDF Archive

中文历史主题书籍 PDF 合集 / A small PDF collection on Chinese history.

## 书目 / Contents

| # | 文件 / File | 书名 / Title | 编者 / Editor | 出版 / Publisher | 大小 Size | SHA-256 |
|---|---|---|---|---|---|---|
| 1 | `太平天国_第三册_中国史学会.pdf` | 太平天国（第三册）· 中国近代史资料丛刊 | 中国史学会 主编 | 上海人民出版社 | 30.66 MB | `9e4777f267e788f250c9843f1c18eec5af9f3d720eec480ab10b4b8f356ce9ac` |

总计约 30.66 MB / 1 file.

## 说明 / Notes

- 所有文件均为 PDF，二进制存储，未使用 Git LFS（单文件均小于 GitHub 100 MB 限制）。
- 扫描版，无文字层（786 页），检索需自行 OCR。
- 文件名中的来源站点信息已去除，仅保留书名与编者。
- 校验完整性 / verify integrity:

```bash
sha256sum -c SHA256SUMS.txt
```

```powershell
Get-Content SHA256SUMS.txt | ForEach-Object {
  $h, $f = $_ -split '\s+', 2
  "$((Get-FileHash -LiteralPath $f.TrimStart('*') -Algorithm SHA256).Hash.ToLower())  $f"
}
```

## 版权 / Copyright

书籍版权归原作者与出版方所有，本仓库仅作个人学习与存档用途。
All rights belong to the respective authors and publishers; this repository is for personal study and archival reference only.
