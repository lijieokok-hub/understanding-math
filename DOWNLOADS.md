# 公开下载文件的计数

这套计数只用于经确认可公开的新附件。不把旧版本、未发布稿件、被隐藏的讲义或私有仓库内容补放到发布页。

1. 在现有公开仓库 `lijieokok-hub/understanding-math`（专题站）或 `lijieokok-hub/lijieokok-hub.github.io`（学术主页恢复后）为本次文件建立一个独立的 GitHub Release，把确认可公开的 PDF、ZIP、PPT 或源码作为 **Release 附件**上传；也可由有权限的维护者通过 GitHub Releases 页面操作。
2. 正式中英文下载按钮使用同一个附件的永久地址：`https://github.com/lijieokok-hub/<repo>/releases/download/<tag>/<file>`。不要用静态路径、Release 页面链接或 raw 链接替代下载按钮。中英文共用同一个计数。
3. 专题站的共享 `reader.js` 会自动读取 GitHub 的附件累计下载次数；学术主页恢复时复用同一个小模块并设置确切部署路径。GitHub API 短时不可用或超限时不显示数字，按钮正常下载。后台也可通过 GitHub API 的 `download_count` 核对。
4. 新版本使用新 Release 附件；不要覆盖已有附件，否则旧附件的计数不会自动传到新版。发布后跑一次实际下载并核对对应附件计数（平台可能短时缓存）。不是独立访客数、登录记录，也不补算既往下载。外部参考文献与直接访问旧静态链接不计入。

没有后台统计脚本收集访客身份、账号、Cookie 或停留时间；本模块只向 GitHub 读取公共的附件汇总数字。GitHub 本身的数据处理仍按其平台规则。

当前首批仅包括中英文第一单元已提供的两份讲义文件；保留原静态入口作为 API 未就绪时的后备。不会把隐藏讲解页加入导航。
