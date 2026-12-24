# multilingual-reranker-small 重排序模型（全量 INT4 ONNX）

上游模型权重的 ONNX 分发，供 HiTi_code「设置 → 本地模型」按需下载。**非官方渠道**，与上游项目及 HiTi_code 项目均无隶属关系。

- 上游模型：<https://huggingface.co/Horizon-Labs/multilingual-reranker-small>
- 词表/配置来源（镜像）：<https://hf-mirror.com/Horizon-Labs/multilingual-reranker-small>
- 许可证：许可证以上游模型卡为准；本地模型目录未附带 LICENSE/NOTICE，发布前建议补全。

## 下载

Release `v1.0` 提供单个 zip 资产，解压后顶层目录为 `multilingual-reranker-small/`，放到 HiTi 模型根的 `Reranker/` 下即可（目标路径 `AI_model/Reranker/multilingual-reranker-small/`）。

| 资产 | 解压后大小 | 直接下载 |
| --- | ---: | --- |
| `multilingual-reranker-small.zip` | 112.0 MB | [下载](https://github.com/xixi3548942758-design/multilingual-reranker-small-ONNX-for-HiTi_code/releases/download/v1.0/multilingual-reranker-small.zip) |

## 目录结构

```
multilingual-reranker-small/
  config.json
  model_int4_full.onnx
  model_int4_full.onnx.data
  tokenizer.json
  tokenizer_config.json
```

> 外部数据约定：model_int4_full.onnx.data 必须与 model_int4_full.onnx 同目录、文件名不可改。

## 校验

Release 同时提供 `SHA256SUMS.txt`（解压后各文件的 SHA-256，路径相对 `{folder}/`）与 `<zip>.sha256`（压缩包自身哈希）。

在解压后的 `{folder}/` 目录内执行：

```bash
sha256sum -c SHA256SUMS.txt
```

Windows PowerShell：

```powershell
Get-Content .\SHA256SUMS.txt | ForEach-Object {
  $h,$p = $_ -split '\s+',2
  $actual = (Get-FileHash -Algorithm SHA256 -LiteralPath $p).Hash.ToLower()
  if ($actual -ne $h) { Write-Error "MISMATCH $p" } }
```

## 使用与再分发

- 同一模型的不同量化档只选一个放入目录，不要同时放。
- 再分发时请保留上游 LICENSE/NOTICE（如发布包内附带），保留模型名称并注明上游出处。
