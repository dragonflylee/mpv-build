# vita-packages

PS Vita (VITASDK) 依赖库打包仓库，供 mpv 等应用交叉编译使用。

## 包含的包

| 包 | 说明 |
|---|---|
| `curl` | HTTP-only 静态库，mbedtls TLS，启用 threaded resolver |
| `mbedtls` | TLS/crypto 库（含 patch） |
| `ffmpeg` | mpv 所需的 FFmpeg（含 patch） |
| `mpv` | 主程序及 Vita 相关 patch |

## 构建

```bash
export VITASDK=/usr/local/vitasdk
./<pkg>/build.sh   # 或使用 vita-packaging 工具打包
```

生成的包输出到 `$prefix`，应用运行时使用 `app0:resources/cacert.pem` 作为 CA 证书。

## 注意

各包目录下的 `VITABUILD` 包含完整构建参数与必要的 patch，修改前请阅读其中的注释说明。