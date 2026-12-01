# 唯心 · 自编译 root（KernelSU fork）

这套东西要你自己签名的内核模块，才能让「唯心」当管理器。核心就是编译时把
`KSU_EXPECTED_HASH` 换成你的签名指纹。

---

## 一、今天就要做：备份原厂镜像（保命）

在还能 root 的时候，把 `init_boot`（和 `boot`）dd 出来存好。

- 用「唯心」App：设置页 → **备份原厂 boot / init_boot**，存在
  `Download/DSH-Go/*_stock.img`
- 或者用官方管理器：安装 → 还原原厂镜像（如果有备份功能）

**没有这个文件就不要刷任何东西。** 有了它，电脑上 `fastboot flash init_boot init_boot_stock.img`
就能救回来。

---

## 二、参数（已经算好，直接用）

| 项 | 值 |
|---|---|
| 包名 | `com.weixin.mask` |
| 应用名 | `唯心` |
| 签名大小 | `0x02ea`（746 字节） |
| 签名哈希 | `33b78d12b1c6bb273c12f478aec4db7180e3ab058aa78de1d651903295a5dd6c` |
| KMI | `android15-6.6`（你的内核 6.6.118-android15） |
| 密钥 | `weixin.jks`，storepass/keypass `weixin123`，alias `weixin` |

---

## 三、编译管理器 APK

依赖：JDK 21、Android SDK（platform 34、build-tools 34）、NDK 27、Rust（`cargo ndk`）。

```bash
# 1) 先编 ksud（管理器 APK 必须有 libksud.so，否则 gradle 直接失败）
cd userspace/ksud
cargo ndk -t arm64-v8a build --release
mkdir -p ../../manager/app/src/main/jniLibs/arm64-v8a
cp target/aarch64-linux-android/release/ksud ../../manager/app/src/main/jniLibs/arm64-v8a/libksud.so

# 2) 编管理器，用你的密钥签名
cd ../../manager
./gradlew assembleRelease \
  -PKSU_PACKAGE_NAME=com.weixin.mask \
  -PKSU_NAME=唯心 \
  -PKEYSTORE_FILE=/绝对路径/weixin.jks \
  -PKEYSTORE_PASSWORD=weixin123 \
  -PKEY_ALIAS=weixin \
  -PKEY_PASSWORD=weixin123
```

产物：`manager/app/build/outputs/apk/release/*.apk`

## 四、编译内核模块

需要 GKI `android15-6.6` 的内核源码 + clang，或者用仓库里的 DDK 流程（Docker）。

```bash
cd kernel
CONFIG_KSU=m CC=clang make \
  KSU_PACKAGE_NAME=com.weixin.mask \
  KSU_EXPECTED_SIZE=0x02ea \
  KSU_EXPECTED_HASH=33b78d12b1c6bb273c12f478aec4db7180e3ab058aa78de1d651903295a5dd6c
```

产物：`kernel/kernelsu.ko`

> 提示：没有本地内核源码时，用 GitHub 上的 `.github/workflows/build-weixin.yml`
> 跑云端编译，它已经填好了上面这些参数，选 KMI `android15-6.6` 即可。

---

## 五、刷入顺序

1. 先把新编的 `kernelsu.ko` 传到手机
2. 用**官方管理器**：安装 → 使用本地 LKM 文件 → 选它 → 刷入 → 重启
3. 重启后官方管理器会显示「未安装」（签名不匹配了）——这是正常的
4. 安装你自己编的**唯心** APK（已签名），打开，它应该显示「工作中」
5. 之后模块、授权、刷 boot 都在唯心里做

## 六、失败怎么救

- 开机卡住 / 没 root：电脑 + 数据线
  ```bash
  fastboot flash init_boot init_boot_stock.img
  fastboot reboot
  ```
- 别忘了先 `fastboot devices` 确认连上，并且 bootloader 是解锁的。

---

## 七、风险

- 新模块和内核版本对不上时，大概率只是**加载失败、没有 root**，不会变砖。
- 但你如果在「唯心里」刷 boot，那是写分区，写错就是真砖——所以第一次
  只用「使用本地 LKM 文件」这条路径。
- 镜像备份没做好之前，不要动 boot 分区。
