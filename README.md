# Weather Mood 🌥

一个把**真实天气**画成**天空**的 Android 动态壁纸。

没有天气 App 那股"数据面板"味：你看到的只有一条缓慢流动的天际线——半透明的白云、压低的乌云、被风吹斜的白色雨丝，以及横向掠过屏幕的细风线。云量、雨量、风向、冷暖全部来自你此刻所在位置的实时天气。

> 图标：🌥 多云

---

## 效果一览

| 天气 | 画面 |
|---|---|
| 晴 / 少云 | 接近纯净的渐变天，只有 1~2 朵极淡的白云缓慢漂过 |
| 多云 / 阴 | 白云数量随云量线性增加，天光逐渐转灰 |
| 小雨 → 暴雨 | 雨丝从稀疏几点到密集细线，天光压暗，乌云从顶部渗出 |
| 雪 | 雨丝变短变慢，落得更轻 |
| 大风 | 风线增多、加速，云跑得更快，雨丝倾斜角变大 |
| 夜间 | 整套配色切成深蓝夜空，元素保持半透明，不刺眼 |

所有元素都是**半透明**的，壁纸上叠什么图标都不挡视线。

## 功能

- **动态壁纸**：30fps 渲染，桌面、锁屏都生效
- **自动定位**：允许定位就用当前位置，拒绝也可手动选城市（不会闪退、不反复索权）
- **城市搜索**：中文/英文关键词检索全球城市
- **画面调节**：云量密度、雨量强度、运动速度三条滑块，实时预览、即时生效
- **离线可用**：天气缓存 20 分钟，断网时继续显示上一次的天空
- **零账号、零广告、零统计**：不收集任何个人信息，不写入任何用户数据

## 数据来源

[Open-Meteo](https://open-meteo.com/) 免费开放接口，无需 API Key、无需注册：

- 实时天气：`https://api.open-meteo.com/v1/forecast`
- 城市检索：`https://geocoding-api.open-meteo.com/v1/search`

用到的字段：`weather_code`、`cloud_cover`、`precipitation`、`wind_speed_10m`、`wind_direction_10m`、`is_day`、`temperature_2m`。

## 下载与安装

1. 直接下载仓库内已构建好的安装包：
   - `apk/WeatherMood-1.0.0.apk` —— 已签名的 release 包（推荐）
   - `apk/WeatherMood-1.0.0-debug.apk` —— 调试包
   也可到 [Releases](../../releases) 页面下载同版本安装包
2. 手机允许「安装未知来源应用」后安装
3. 打开 App → 点「设为动态壁纸」→ 选择 Weather Mood → 设置壁纸

系统要求：**Android 7.0 (API 24)** 及以上。

## 项目结构

```
app/src/main/java/com/weathermood/
├── MainActivity.kt                 主界面：天气状态、滑块、城市搜索、壁纸入口
├── data/
│   ├── WeatherSnapshot.kt          天气数据模型 + WMO 代码中文映射
│   ├── WeatherRepository.kt        Open-Meteo 拉取、城市检索、定位兜底
│   └── SkyPrefs.kt                 参数存储（SharedPreferences）
├── render/
│   ├── SkyScene.kt                 天气 → 画面参数映射（核心规则都在这）
│   └── SkyRenderer.kt              粒子渲染：云 / 雨丝 / 风线 / 天光渐变
├── ui/
│   └── PreviewSkyView.kt           设置页预览（与壁纸共用同一渲染器）
└── wallpaper/
    └── WeatherMoodWallpaperService.kt  动态壁纸引擎（30fps 循环）
```

渲染思路：云不是贴图，而是用多个径向渐变圆点叠成云团、半分辨率绘制后双线性放大得到的柔边位图（预渲染 3 种形态复用）；雨丝是带倾斜的白色短线；风线是两端渐隐的 `LinearGradient` 描边直线。全部在 `Canvas` 上直接画，不占用额外图片资源。

## 权限说明

| 权限 | 用途 | 拒绝后果 |
|---|---|---|
| `INTERNET` | 拉取天气 | 只能用缓存/示例天空 |
| `ACCESS_NETWORK_STATE` | 判断网络可用性 | 无 |
| `ACCESS_COARSE_LOCATION`（可选） | 城市级定位 | 需手动选城市，功能完整 |

定位只用城市级粗略位置，不读取精确坐标轨迹，不后台上传。

## 许可

[MIT](LICENSE)

天气数据版权归 Open-Meteo 所有，使用遵循其 [CC BY 4.0](https://open-meteo.com/en/license)。

## 构建

仓库已内置 Gradle Wrapper，无需本地安装 Gradle（发行包走腾讯云镜像，国内可直连）：

```bash
cd WeatherMood
./gradlew assembleDebug        # 调试包
./gradlew assembleRelease      # 未签名 release 包
```

需本地具备 JDK 17 与 Android SDK（platform 34 / build-tools 34.0.0），或在 `local.properties` 中写入 `sdk.dir=...`。

Windows 下使用 `gradlew.bat` 执行相同命令。

## 签名

正式包 `WeatherMood-1.0.0.apk` 由 `apksigner` 签名，签名信息：

| 项 | 值 |
| --- | --- |
| 密钥库 | `weathermood.keystore`（PKCS12） |
| 别名 | `weathermood` |
| 算法 | RSA 2048 / SHA256withRSA |
| 有效期 | 10950 天（约 30 年） |
| 库口令 / 密钥口令 | `weathermood2026` |

自行复现签名：

```bash
apksigner sign --ks weathermood.keystore --ks-key-alias weathermood \
  --out WeatherMood-1.0.0.apk app/build/outputs/apk/release/app-release-unsigned.apk
apksigner verify WeatherMood-1.0.0.apk
```

> 注意：该密钥库口令为示例口令，正式上架请替换为自己的私有密钥并妥善离线保存；遗失密钥将无法再对已发布应用进行升级签名。
