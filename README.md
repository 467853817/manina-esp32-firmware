# Manina / ESP32 iPhone Agent 固件自动编译

这个仓库用 GitHub Actions 自动从官方源码编译 XIAO ESP32S3 固件，方便没有电脑的用户用**安卓手机**直接烧录。

官方源码：https://github.com/onehumanbeing/esp32-iphone-agent

## 怎么获取固件

1. 打开本仓库 → 点击 **Actions**
2. 选择左侧 **Build Manina ESP32 Firmware**
3. 点击右侧 **Run workflow** → 再点绿色 **Run workflow**
4. 等待编译完成（大约 3~6 分钟）
5. 编译成功后：
   - 在 Actions 运行记录里下载 **Artifacts**（`manina-esp32-firmware`）
   - 或者到 **Releases** 页面下载对应版本的 .bin 文件

仓库地址：https://github.com/467853817/manina-esp32-firmware

## 安卓手机烧录方法（推荐）

### 需要准备
- 安卓手机（支持 OTG）
- USB-C OTG 转接头 / 线
- 能传数据的 USB 线（连接 XIAO ESP32S3）

### 推荐 App
1. **ESP32_Flasher**（Google Play 搜索）
2. 或 **ESPFlash**（serialflow）

### 烧录步骤
1. 下载本仓库生成的固件文件到手机
2. 用 OTG + 数据线把 XIAO ESP32S3 连到手机
3. 打开烧录 App，选择芯片 **ESP32-S3**
4. 添加文件并设置地址：

| 文件 | 地址 |
|------|------|
| bootloader*.bin | `0x0` 或 `0x0000` |
| partitions*.bin | `0x8000` |
| 主程序 (hid_bridge 或 app) | `0x10000` |

如果生成了 `manina-esp32s3-factory.bin`，直接烧录到 **0x0** 即可。

5. 点击 Flash，等待完成。

> 部分板子需要按住 BOOT 键再连接 / 复位进入下载模式。

## 说明
- 默认编译的是官方推荐的 **USB + Bluetooth HID 双模式** 固件（8MB Flash + OPI PSRAM）
- 与官方网页烧录的固件一致
- 编译失败或地址不对时，把 Actions 日志发我，我帮你调整

---
仅用于个人学习与使用，固件版权归原作者所有。
