# Reloc v1.0.7 Hi-ELON：GitHub Actions 云端编译（未签名 IPA）

此工程已加入 `.github/workflows/unsigned-ipa.yml`。它会在 GitHub 托管的 macOS 15 runner 上安装 XcodeGen、根据 `project.yml` 生成 Xcode 工程、用 iOS SDK 编译 `Reloc`，并将 `.app` 放入 `Payload/` 后打包为未签名 `.ipa`。

## 重要说明

- 这只是**未签名 IPA**，不是可直接安装到 iPhone 的成品。
- 之后仍需使用有效的 Apple 签名证书、描述文件和正确的 entitlements 重新签名。
- 未签名构建不包含有效的设备安装授权；某些依赖签名 entitlements / provisioning profile 的能力，必须在后续签名时正确配置。
- 本工作流不需要把 Apple 证书、密码或 provisioning profile 上传到 GitHub，也不需要配置任何签名 Secret。
- 这个文件只配置构建，不会自动把工程推送到你的 GitHub 账号；需要你自己创建仓库并上传源码。

## 操作步骤

1. 登录 GitHub，创建一个新的 **Private** 仓库（建议私有，避免公开你自己的后续改动）。
2. 下载并解压 `Reloc-1.0.7-Hi-ELON-cloudbuild.zip`。
3. 将解压后的 `Reloc-1.0.7` 文件夹里的**全部内容**上传到新仓库根目录。确认 `.github/workflows/unsigned-ipa.yml` 也上传了（`.github` 是隐藏目录）。
4. 确认 workflow 已在默认分支上：打开仓库的 **Actions** 页面。
5. 选择 **Build unsigned iOS IPA** → **Run workflow** → 再点 **Run workflow**。
6. 等待任务完成。成功后打开该次运行页面底部的 **Artifacts**，下载 `Reloc-1.0.7-Hi-ELON-unsigned-IPA`。
7. 解压下载的 artifact，即可得到 `Reloc-1.0.7-Hi-ELON-unsigned.ipa`。

## 如果构建失败

打开对应 Actions 运行记录，展开红色失败步骤，将完整错误日志发给我。我可以根据实际日志调整构建配置。不要把 Apple 私钥、证书密码或账号密码贴到聊天里。

## 本次工作流实际执行的构建命令

```bash
xcodebuild \
  -project Reloc.xcodeproj \
  -scheme Reloc \
  -configuration Release \
  -sdk iphoneos \
  -destination 'generic/platform=iOS' \
  CODE_SIGNING_ALLOWED=NO \
  CODE_SIGNING_REQUIRED=NO \
  CODE_SIGN_IDENTITY="" \
  build
```
