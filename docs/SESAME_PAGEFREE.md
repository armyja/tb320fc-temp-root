# 推荐路线：Sesame 的 page-free select_stack（2026-12-30 实测）

> 结论：**这条路线第一次就成功（约 12 秒）**，不再出现旧路线的内核 panic。
> 在这台 TB320FC（`5.10.209-android12-9-gef44381c3e04-ab50`）上实测 3/3 次冷启动通过。
>
> **v7 App 已经内置这条路线**（`assets/ghostlock.so` = Sesame r13-rc6 的 `libghostlock.so`，
> `assets/transport.json` = 本文「本机 profile」解析出的 page-free transport；已与设备上
> `libextract.so --resolve-profile` 现场生成的那份逐键比对一致）。**App 界面点击 2/2 次冷启动成功**
> （2026-12-30 15:21、15:27，各约 12 秒，`su -c id` = uid=0 / Enforcing）。下面保留命令行复现步骤。

## 为什么换这条

我们的 APK 基于 upstream GhostLock 的 **page-based** `select_stack` 路线：
它要先泄漏一个页、释放、再用受控内容回收，并指望分配器还回同一页。
这页一旦被别的对象拿走，内核就会在 `pselect pre-select attempt=1/4` 直接 panic（设备重启）——
2026-12-29/30 连续 7 次失败都是这个点，日志逐行比对参数完全一致。

[Sesame](https://github.com/Haoyu-UT/sesame-root)（GhostLock 的 fork）把主路线改成 **page-free**：
锁不再放在喷射的页上，而是放在内核 .bss 的固定锚点区（本机 `anchor = 0x2a4a598`，4096 B，stride 32）。
不依赖页面回收，也就没有"页被抢走"的 panic。

## 本机 profile

已经生成好一份带 anchor（page-free）的 v4 profile：

```
profile/tb320fc-5.10.209-sesame-anchor.conf
```

关键字段：`route=select_stack`、`carrier=native`、`lock_source=page_free`、`anchor={image 0x2a4a598, bytes 4096, stride 32}`、
`phys {load 0xa8000000, offset 0x80000000}`、`stride=960`（来自 `/proc/slabinfo` 的 `mm_struct … 960`）。

## 怎么用（adb，实测流程）

```sh
# 1) 下载 Sesame r13-rc6（arm64），解到 /data/local/tmp
adb push Sesame-r13-rc6-arm64-debug.apk /data/local/tmp/sesame.apk
adb shell 'rm -rf /data/local/tmp/sesame && mkdir -p /data/local/tmp/sesame \
  && cd /data/local/tmp/sesame && unzip -q /data/local/tmp/sesame.apk \
  && chmod 755 lib/arm64-v8a/*.so'

# 2) 把本机 boot.img 推到平板（或直接复现生成）
adb push boot_17.0.350_stock.img /data/local/tmp/boot.img

# 3) 生成 profile（关键：--stride 960、--anchor）
adb shell 'cd /data/local/tmp/sesame && lib/arm64-v8a/libextract.so /data/local/tmp/boot.img \
  --phys 0xa8000000 --phys-offset 0x80000000 --soc-family qcom --stride 960 --device TB320FC \
  --route select_stack --format conf --anchor --out /data/local/tmp/sesame/profile-anchor.conf'

# 4) 解析 transport（锁源选 1=page_free）
adb shell 'cd /data/local/tmp/sesame && lib/arm64-v8a/libextract.so \
  --resolve-profile profile-anchor.conf --out work/transport.json \
  --include-dir /data/local/tmp/sesame/assets/kernel_profiles'

# 5) 运行（等价于 execute.sh 的环境；ksud 从已装 KernelSU 的 libksud.so 解出）
adb shell 'cd /data/local/tmp/sesame && WORK=/data/local/tmp/sesame/work && \
  setsid env GHOSTLOCK_HOME=$WORK TMPDIR=$WORK HOME=$WORK \
    GHOSTLOCK_KSU_LOG=$WORK/.ghostlock_ksu.log \
    GHOSTLOCK_HANDOFF_TARGETS="ksu|me.weishu.kernelsu|$WORK/ksud|android12-5.10" \
    GHOSTLOCK_ANCHOR_TRUSTED=1 \
    lib/arm64-v8a/libghostlock.so --load-prebuilt-profile $WORK/transport.json \
    --dump-kernel-log $WORK/debug > $WORK/execute.log 2>&1'
adb shell 'tail -c 4000 /data/local/tmp/sesame/work/execute.log'
```

成功标志：

```
[*] pselect route setup shift=-2 page=0000000000000000 fake_lock=0000000000000000 ...
[*] pselect returned ret=4 errno=0
[*] child uid = 0
[+] child is root!
[+] KernelSU module loaded
[+] KernelSU ready
```

之后 `adb shell su -c id` → `uid=0(root) … context=u:r:ksu:s0`；`getenforce` 仍是 `Enforcing`。

> 也可以直接装 Sesame APK，在界面里导入 `profile/tb320fc-5.10.209-sesame-anchor.conf`，
> 选 `select_stack / native / page_free` 后点运行（本文件只记录了 adb CLI 的实测路径）。

## 重启之后

临时 root 重启即失效。重启后重新执行上面的第 4、5 步即可（profile 不用重新生成，除非内核变了）。
用 `execute.sh` 时需要按提示回答：锁源默认 `1`、ksud 路径回车用默认、anchor 状态输入 `yes`
（`printf '\n\nyes\n' | sh execute.sh profile-anchor.conf` 即可；注意它的解析器会先吃掉一行输入）。

## 备注

- 2026-12-30 验证：**3/3 次冷启动成功**（每次先重启到干净状态再跑），单次约 12 秒，无 panic。
  样本还不多，但机制上消除了 page-based 的 panic 来源。
- 使用边界与之前相同：不要 kill 承载 root 的进程、不要 `rmmod kernelsu`、不要刷机。
- Sesame 也是 Apache-2.0；其 profile 格式是 v4，与旧版 v2 不同（见 `docs/SESAME_PAGEFREE.md`）。
