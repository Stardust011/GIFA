# GIFA 软件更新

在「设置 → 软件更新」可手动检查 [GitHub Releases](https://github.com/Stardust011/GIFA/releases?q=csharp-v)。当前构建固定 ECDSA P-384 更新公钥，可验证签名清单和 ZIP 的 SHA-256；退出后解压到新目录，不要覆盖旧版或已有程序目录。

## 正式版发布约定

- 发行标题使用 `GIFA vX.Y.Z`。为与 Electron 历史发行区分，更新通道仍使用 `csharp-vX.Y.Z` 标签，只识别非草稿、非预发行版本，不会降级。旧更新器仍读取 GitHub 的 Latest Release，因此不要把同仓库的正式版设为 Latest。安装程序和自包含绿色包从发布页手动获取；应用内校验下载只接受上述 ZIP 名称及大小限制。
- 更新信任根是固定于 [ReleaseUpdates.cs](ReleaseUpdates.cs#L25) 的 ECDSA P-384 公钥（DER SubjectPublicKeyInfo 的 Base64）。正式版 workflow 仅从 `CERTIFICATE_PRIVATE` repository secret 读取匹配的 PEM 私钥，对更新清单签名；不得将私钥写入仓库、日志或制品。该信任根不从文件、环境或 GitHub 载入，也不复用 Electron 密钥。
- 同一正式版上传 `GIFA-update.json`。它是 UTF-8 JSON，字段只有 `payload` 和 `signature`（均为标准 Base64）。`payload` 表示 UTF-8 JSON 的原始字节，包含且仅包含 `schema`（整数 `1`）、`product`（内部更新身份 `GIFA-CSharp`）、`version`（无前缀的 `X.Y.Z`）、`name`（严格匹配 ZIP 名）、`size`（最终 ZIP 字节数，最多 128 MiB）和 `sha256`（小写十六进制）。`signature` 是对这些原始字节的 ECDSA P-384/SHA-384 IEEE P1363 签名；清单最多 64 KiB。签名后不得重新构建同名资产。
- 正式版 tag 构建还使用相同证书对便携包内所有 EXE 及安装程序进行 Windows Authenticode 签名，采用 SHA-256 文件摘要和 RFC 3161 时间戳。公开证书位于 [release-code-signing-cert.pem](release-code-signing-cert.pem)；PEM 私钥只由 `CERTIFICATE_PRIVATE` secret 提供，临时 PFX 在签名 job 结束时删除。代码签名与更新清单签名用途不同。该证书由自定义 CA 签发；客户端若不信任其证书链，Windows 仍可能显示不受信任的发布者或 SmartScreen 警告。
- 仅在用户选择保存目录后重新检查发行与签名，然后下载并校验完整 ZIP，再保存为新文件。不会覆盖文件、解压、执行或安装下载内容，也不会退出或重启应用。

本版不支持应用内安装或更新器交接。旧 Electron 更新器不能用于正式版。

离线测试（.NET 10 SDK；仅使用内存模拟 HTTP 和临时测试密钥）：`dotnet run --project Update/.tests/Update.OfflineTests.csproj`。
