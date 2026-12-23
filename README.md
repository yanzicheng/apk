# 安卓安装包下载

所有安装包都放在 [Releases](../../releases) 里。打开对应版本，点附件的文件名就会直接开始下载，不用登录、不用注册。

---

## 一、发给别人的下载链接

**最新版（推荐，链接永远不变）**

```
https://github.com/yanzicheng/apk/releases/latest/download/文件名.apk
```

**指定某个固定版本**

```
https://github.com/yanzicheng/apk/releases/download/v1.0.0/文件名.apk
```

> 关键点：`latest/download/` 后面跟的是**附件文件名**，不是应用名。所以每个应用固定用一个文件名（比如 `hetun.apk`、`miaokan.apk`），以后发新版链接就不用改。

---

## 二、自己上传新版本（网页三步）

1. 打开仓库 → 右侧 **Releases** → **Draft a new release**
2. **Choose a tag** 里填版本号，例如 `v1.0.0`（没有就点 “+ Create new tag”）；**Release title** 填应用名，例如 `河豚 7.0.3 去广告版`
3. 把 `.apk` 文件拖进下方的 **Attach binaries by dropping them here** 框，等进度条传完，点 **Publish release**

传完在附件上右键「复制链接地址」，得到的就是直链。

---

## 三、几条必须知道的限制

| 项目 | 说明 |
|---|---|
| 单个附件大小 | 最大 2GB |
| 仓库可见性 | 必须是 Public，私有仓库的下载链接别人打不开 |
| 不要把 APK 放进代码仓库 | 单文件超过 100MB 会被直接拒绝，只能走 Releases |
| 附件文件名 | 用英文、数字、短横线，别用中文（链接里会变成 %E6%B2%B3... 这种乱码） |
| 国内下载速度 | 官方直连时快时慢，必要时在链接前加加速前缀，例如 `https://gh-proxy.com/` + 原链接 |

---

## 四、安装提示

- 手机：设置里允许「安装未知来源应用」后再装
- 电视：拷到 U 盘插电视安装，或用当贝/小白文件管理器读取
