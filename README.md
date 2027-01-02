# 高质量<免费>交流群

[IPQ技术讨论群](https://qm.qq.com/q/v7nMhzB4oU)

# 高质量<付费>中转站

[LiBwrt-Ai](https://api.zipimg.cn/register?aff=LR7FSZ2ZZ4D3)

# 本地编译器

https://github.com/VIKINGYFY/OWRT-Tools.git

# 自用修改版插件

https://github.com/VIKINGYFY/packages.git

# CloseWRT-CI

源码：

https://github.com/chasey-dev/immortalwrt-mt798x-rebase.git

https://github.com/Yuzhii0718/immortalwrt-mt798x-6.6-padavanonly.git

# U-BOOT

全新UBOOT支持开源和闭源固件：

https://github.com/VIKINGYFY/UBOOT-CI/releases

# 注意

本项目仅支持编译带有defconfig目录的MTK SDK闭源项目。

# 固件简要说明

固件每周一早上5点自动编译。

固件信息里的时间为编译开始的时间，方便核对上游源码提交时间。

# 目录简要说明

workflows——自定义CI配置

Scripts——自定义脚本

Config——自定义配置

# WMA301 2.1 专属固件

在 GitHub Actions 选择 **WMA301-2.1** → **Run workflow** 即可单独编译。

- 设备：仅 `tplink_wma301_2.1`（stock layout）
- 源码：`Yuzhii0718/immortalwrt-mt798x-6.6-padavanonly` / `openwrt-24.10-6.6`
- 所有构建统一使用 `firewall4`（nftables）和 `apk` 包管理器
- 专属设备配置：`Config/WMA301-2.1.txt`，其余通用配置共用 `Config/GENERAL.txt`
- 使用独立构建缓存，只清理本专属工作流的 Release，不影响 `CWRT-ALL` 的 MT7981/MT7986 构建

#
[![Stargazers over time](https://starchart.cc/VIKINGYFY/CloseWRT-CI.svg?variant=adaptive)](https://starchart.cc/VIKINGYFY/CloseWRT-CI)
