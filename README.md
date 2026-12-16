# FongMi TV 5.9.3 云端编译

参考成熟方案（xixu-me / Yuhaitao-920）实现，从公开源码完整编译 FongMi/TV APK。

## 原理（两阶段编译）
FongMi/TV 官方源码不含预编译的 Media3 AAR（mpv/ffmpeg/exo 资源），必须：
1. 阶段1：先编译定制 Media3（Diaojiangjun/media @ release-1.11.0-fongmi）产出 20 个 AAR
2. 阶段2：把这些 AAR 放进 FongMi/TV 的 app/libs，再编译出 APK

## 缓存
- Gradle 依赖缓存
- 编译好的 Media3 AAR 缓存（按 media_ref 分支名做 key，命中则跳过阶段1，大幅提速）

## 如何编译
1. 打开 Actions → 「Build FongMi TV 5.9.3 (cached AARs)」→ Run workflow
2. 参数保持默认即可（tv_ref=fongmi 官方最新，media_ref=release-1.11.0-fongmi）
3. 首次会慢（需编译 Media3 + 下载依赖），之后命中缓存会快很多
4. 编译完成后：
   - APK 在该次 Run 页面底部的 Artifacts 下载
   - 同时会创建一个 Release（tag 形如 from-source-5.9.3-N）

## 产物
生成 4 个变体：leanback（电视端）/ mobile（手机端）× arm64-v8a / armeabi-v7a

## 说明
- 自签名 APK，功能与官方一致，但非字节级相同
- 想跟进官方升级：只需重新 Run workflow（默认拉取 fongmi 分支最新）
- 若官方更换 Media3 播放 API，前置检查会提示，届时需调整 media_ref
