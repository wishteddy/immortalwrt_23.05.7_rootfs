# 纯净 ImmortalWrt Rootfs 构建

用 GitHub Actions 从 ImmortalWrt 官方源码编译一份**纯净**的 `armsr/armv8` rootfs，并上传到 GitHub Release，
供后续 [ophub/amlogic-s9xxx-openwrt](https://github.com/ophub/amlogic-s9xxx-openwrt) 的打包 Action 配内核出固件。

## 目录结构

```
.
├── .github/workflows/
│   └── build-rootfs.yml      # 编译 + 上传 Release 的 workflow
├── config/
│   └── rootfs.config         # ★ 你要维护的唯一文件：OpenWrt .config 片段
├── files/                    # （可选）要覆盖进 rootfs 的自定义文件，保持目录结构
│   └── etc/banner
└── README.md
```

核心思路：**`.config` 独立成文件**，workflow 运行时 `cp config/rootfs.config immortalwrt/.config && make defconfig`。
以后加减组件只改 `config/rootfs.config`，不用碰 `.yml`。

## 使用步骤

1. 把本目录内容推到你自己的 GitHub 仓库。
2. 仓库 **Settings → Actions → General → Workflow permissions** 选 **Read and write permissions**（否则推 Release 会 403）。
3. **Actions → Build Pure Rootfs → Run workflow**，按需填写参数：
   - `immortalwrt_version`：如 `v23.05.7`
   - `rootfs_tag`：Release tag 名，默认 `pure-rootfs`（第二阶段打包时按此 tag 下载）
   - `config_file`：配置文件路径，默认 `config/rootfs.config`
   - `use_cache`：是否启用 ccache / staging_dir 缓存（强烈建议开）
4. 跑完后在对应 Release 里得到 `immortalwrt-23.05.7-armsr-armv8-rootfs.tar.gz`。

## 怎么加减组件

只改 `config/rootfs.config`：

- 加组件：新增一行 `CONFIG_PACKAGE_xxx=y`
- 去组件：把整行改成 `# CONFIG_PACKAGE_xxx is not set`
- 依赖由 `make defconfig` 自动补全，无需手写全量配置。

改完提交，重新 Run workflow 即可。包名可在本地 `make menuconfig` 搜索，或对照官方 packages 目录确认。

## 关于“纯净”

纯净度完全由 `config/rootfs.config` 决定。打包阶段（ophub `remake`）会把 rootfs 里自带的 kmod
统一替换成与内核同源的模块，因此**不需要**在 rootfs 阶段纠结内核模块，只管用户态要哪些包即可。

追求极致纯净：把 `rootfs.config` 里的 Luci 段、文件系统段逐条注释，只留 `base-files` + 你真正需要的包。

## 与内核解耦

本流程产出的 rootfs 与具体盒子无关。内核、dtb、u-boot 由后续 ophub 打包阶段注入，
所以这里固定用通用的 `armsr/armv8` target，不绑定任何设备。
