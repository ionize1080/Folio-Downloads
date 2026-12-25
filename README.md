# Folio Pro for Windows

这里提供 Folio Pro 的 Windows x64 便携版、校验文件和相关第三方组件的对应源码。

[查看全部版本](https://github.com/ionize1080/Folio-Downloads/releases) · [查看测试版 pro.2](https://github.com/ionize1080/Folio-Downloads/releases/tag/v3.0.1-pro.2)

## 下载与使用

1. 在版本页的 Assets 中选择名称以 `-portable-win-x64.zip` 结尾的文件。GitHub 自动生成的 Source code 仅含此下载仓库的说明文件。
2. 用 PowerShell 的 `Get-FileHash -Algorithm SHA256` 核对 ZIP 与同版 `SHA256SUMS.txt`。解压到独立目录，打开 `Folio-Pro\Folio.exe`。
3. 测试版请先用文档副本验证编辑、另存和打印。当前测试包带有 Folio 更新签名，Windows 可执行文件尚未做 Authenticode 签名。

pro.2 的界面和随包文档保留了构建时的私有预览版字样。这里提供相同的已签名文件，下载无需登录。旧版用户可把新版本的完整 ZIP 保存在 Windows 默认下载目录，再打开 Folio Pro 的检查更新窗口。安装前请先保存工作。

## 第三方组件

各组件的授权、版权声明和库替换说明见便携包内的 `THIRD-PARTY-NOTICES.md`、`FOLIO-BASE-LICENSE.txt` 和 `docs`。每个版本的附件另附 FFmpeg 与 pikepdf 的对应源码。原有开源授权保持有效。
