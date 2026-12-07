# Raphael Perf Kernel — crDroid 16

**Redmi K20 Pro / Mi 9T Pro (raphael, raphaelin)** üçün performansa yönəlmiş kernel.
crDroid 16-nın rəsmi kernel-i (`16.0-raphael`, Linux 4.14) əsasında hazırlanıb.

> ⚠️ Kernel-i öz riskinizlə flash edin. Flash etməzdən əvvəl recovery-dən **boot bölməsinin backup-ını** götürün.

## Xüsusiyyətlər

| Dəyişiklik | Təsiri |
|---|---|
| **Thermal floor** | Qızanda CPU tezliyi müəyyən həddən aşağı düşmür: silver ≥ 1.32 GHz, gold ≥ 1.88 GHz, prime ≥ 2.07 GHz. Uzun oyun və ağır yük altında performans daha stabil qalır. |
| **Touch boost** | Ekrana toxunanda silver nüvələr 1.32 GHz-ə, gold nüvələr 1.5 GHz-ə qalxır və 120 ms bu tezlikdə qalır. Scroll və app açılışları daha axıcı olur. |
| **-O3 + CPU tuning** | Kernel `-O3`, `-mcpu=cortex-a55 -mtune=cortex-a76` ilə yığılıb (Kryo 485 nüvələri üçün). |
| **OSM LUT unlock** | Firmware tezlik cədvəlindəki gizli "tək nüvə" tezlik pillələrini açır, əgər çipinizdə varsa. |
| KernelSU + SUSFS | crDroid kernel-indən olduğu kimi saxlanılıb. |

### CPU overclock haqqında
Snapdragon 855-də CPU tezlikləri və voltajları firmware (OSM) və hardware (CPR) tərəfindən idarə olunur. Kernel cədvələ yeni tezlik əlavə edə bilmir. Ona görə maksimum tezlik dəyişmir: prime nüvə 2.84 GHz, gold 2.42 GHz, silver 1.78 GHz olaraq qalır. Bu kernel CPU-nun həmin tezliklərə daha tez çatmasını və orada daha uzun qalmasını təmin edir.

Gizli tezliklərin olub-olmadığını görmək üçün:
```sh
su -c 'dmesg | grep osm-lut'
cat /sys/devices/system/cpu/cpu7/cpufreq/scaling_available_frequencies
```

## Quraşdırma
1. [Releases](../../releases) bölməsindən zip-i yükləyin.
2. Recovery-də (OrangeFox / TWRP) **boot** bölməsinin backup-ını götürün.
3. Zip-i flash edib telefonu yenidən başladın.

Zip yalnız kernel-i (`Image`) və `dtb`-ni dəyişir. ROM-un ramdisk-inə və dtbo-suna toxunmur.

**Telefon açılmasa:** recovery-dən boot backup-ını geri yükləyin və ya ROM-u yenidən flash edin.

## Tənzimləmə (root)
Thermal floor dəyərləri silver, gold və prime klasterləri üçün kHz-lə verilir. `0` həmin klaster üçün limiti söndürür:
```sh
# daha sərin və qənaətli rejim
su -c 'echo 0,0,0 > /sys/module/cpu_cooling/parameters/thermal_floor_khz'
# standart dəyərlər
su -c 'echo 1324800,1881600,2073600 > /sys/module/cpu_cooling/parameters/thermal_floor_khz'
```

Touch boost parametrləri:
```sh
cat /sys/module/cpu_boost/parameters/input_boost_freq
cat /sys/module/cpu_boost/parameters/input_boost_ms
```

Bu dəyərlər telefon yenidən başlayanda standarta qayıdır.

## Mənbədən build
```sh
git clone -b raphael-perf https://github.com/Linyx9/android_kernel_xiaomi_sm8150
cd android_kernel_xiaomi_sm8150
M="make O=out ARCH=arm64 LLVM=1 LLVM_IAS=1 CC=clang DTC_EXT=$(which dtc)"
$M vendor/sm8150-perf_defconfig
ARCH=arm64 scripts/kconfig/merge_config.sh -O out -m out/.config \
  arch/arm64/configs/vendor/xiaomi/sm8150-common.config \
  arch/arm64/configs/vendor/xiaomi/raphael.config
$M olddefconfig
$M -j$(nproc)
```
Nəticə: `out/arch/arm64/boot/Image` və `out/arch/arm64/boot/dts/qcom/sm8150*-xiaomi.dtb`. Bunları [AnyKernel3](https://github.com/osm0sis/AnyKernel3) ilə paketləyin. `dtb` faylı bütün `.dtb`-lərin `cat` ilə birləşdirilməsindən alınır.

Clang 23 + LLD ilə test olunub.

## Təşəkkürlər
- [crDroid](https://github.com/crdroidandroid): əsas kernel mənbəyi
- [osm0sis](https://github.com/osm0sis/AnyKernel3): AnyKernel3
- KernelSU və SUSFS tərtibatçıları

## Lisenziya
GPL-2.0, Linux kernel ilə eyni lisenziya ([COPYING](COPYING)).
