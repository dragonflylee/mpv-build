# pacbrew-portlibs

为 **PS4（OpenOrbis / PacBrew 工具链）** 交叉编译 [mpv](https://mpv.io/) 所需依赖库的 PKGBUILD 集合。

## 构建方式

### 1. 使用 Docker 镜像

```bash
docker build --network host -t ghcr.io/dragonflylee/pacbrew:20261222 .
docker run --rm -it -v "$PWD":/work -w /work ghcr.io/dragonflylee/pacbrew:20261222 bash
```

### 2. 本地手动构建

按依赖顺序编译：

```bash
for pkg in mbedtls SDL2 dav1d ffmpeg libmpv libcurl; do
  (cd "$pkg" && makepkg -sciCf --noconfirm)
done
```

### 3. GitHub Actions

推送代码或手动触发 `.github/workflows/portlibs.yaml` 即可自动构建并发布：

- 下载页：`https://github.com/dragonflylee/mpv-build/releases/tag/pacbrew`

## 许可证

项目本身遵循 [Apache-2.0](LICENSE)，各软件包遵循其各自上游许可证。