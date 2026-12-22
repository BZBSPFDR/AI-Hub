# 第三方组件与修改说明

完整许可和作者声明保存在本目录旁的 [licenses](licenses/) 文件夹。分发时请保留它们。下列名称仅用于识别兼容性及来源。第三方厂商不为本产品背书。

| 组件 | 用途及分发说明 | 随附条款 |
|---|---|---|
| TriBody · AFangTeam | 基于 MIT 授权的监控及协作代码调整了界面、工作流和本机接入 | [TriBody](licenses/TriBody.txt) |
| [CPython 3.12.10](https://docs.python.org/3.12/license.html) | 随附精简 Windows 运行环境。调整模块集合和搜索路径，将 PyYAML 模块放入标准库压缩包。保留原始许可，未修改解释器二进制。 | [PSF 及 Windows 附加条件](licenses/Python.txt) · [标准库声明](licenses/CPython-notices.txt) |
| [PyYAML 6.0.3](https://github.com/yaml/pyyaml) | YAML 配置处理，MIT | [PyYAML](licenses/PyYAML.txt) |
| [Node.js 26.13.1](https://github.com/nodejs/node/blob/v26.13.1/LICENSE) | 本机脚本运行时，包含 Node.js 自身及其依赖的许可 | [Node](licenses/Node.txt) |
| [Microsoft WebView2 SDK 1.0.2903.40](https://www.nuget.org/packages/Microsoft.Web.WebView2/1.0.2903.40) | Core、WinForms 和 x64 Loader，遵守随包的 Microsoft 许可与第三方声明 | [许可](licenses/WebView2-LICENSE.txt) · [声明](licenses/WebView2-NOTICE.txt) |
| OpenSSL 3.0.16 | Python 的 SSL 与密码库，Apache-2.0 | [OpenSSL](licenses/OpenSSL.txt) |
| Expat 2.7.1、zlib 1.3.1、libmpdec 2.5.1 | Python 的 XML、压缩与十进制运算依赖 | [Expat](licenses/Expat.txt) · [zlib](licenses/zlib.txt) · [libmpdec](licenses/libmpdec.txt) |
| libffi、bzip2、Unicode 数据、liblzma | Python 运行时相关依赖，XZ 项目仅使用 liblzma | [Python](licenses/Python.txt) · [Unicode](licenses/Unicode.txt) · [XZ](licenses/XZ.txt) |
| [SQLite 3.49.1](https://www.sqlite.org/copyright.html) | 本地数据库引擎，SQLite 上游声明核心代码属公有领域 | 参见上游声明 |

Windows、.NET Framework、Edge WebView2 Runtime和 AI 客户端由用户按各自许可另行取得。未附带模型权重、订阅或账号。

便携版及社区版在应用目录内附带 CPython 3.12.10 随附的 vcruntime140.dll 和 vcruntime140_1.dll。请保留 licenses/Python.txt 中 Microsoft 可再分发代码条款。WebView2 Runtime 由用户按需从 Microsoft 获取。
