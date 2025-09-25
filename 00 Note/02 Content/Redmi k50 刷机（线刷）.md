tag: #刷机

## 1. 进入adb及fastboot界面

```adb reboot
fastboot reboot fastboot
adb reboot fastboot
ls
fastboot delete-logical-partition product_a
fastboot set_active a
fastboot -w\
```
## 2. 开始刷入组件

```
fastboot flash apusys_a images\apusys.img 
cd ..
fastboot flash apusys_a images/apusys.img 
fastboot  flash apusys_b images/apusys.img
fastboot flash audio_dsp_a images/audio_dsp.img
fastboot  flash audio_dsp_b images/audio_dsp.img
fastboot flash ccu_a images/ccu.img
fastboot flash ccu_b images/ccu.img 
fastboot flash dpm_a images/dpm.img
fastboot flash dpm_b images/dpm.img 
fastboot flash dtbo_a images/dtbo.img
fastboot flash dtbo_b images/dtbo.img
fastboot flash gpueb_a images/gpueb.img
fastboot flash gpueb_b images/gpueb.img
fastboot flash gz_a images/gz.img
fastboot flash gz_b images/gz.img
fastboot flash lk_a images/lk.img
fastboot flash lk_b images/lk.img
fastboot flash logo_a images/logo.img 
fastboot flash logo_b images/logo.img
fastboot flash mcf_ota_a images/mcf_ota.img 
fastboot flash mcf_ota_b images/mcf_ota.img 
fastboot flash mcupm_a images/mcupm.img
fastboot flash mcupm_b images/mcupm.img 
fastboot flash md1img_a images/md1img.img
fastboot flash md1img_b images/md1img.img
fastboot flash mvpu_algo_a images/mvpu_algo.img
fastboot flash mvpu_algo_b images/mvpu_algo.img 
fastboot flash pi_img_a images/pi_img.img
fastboot flash pi_img_b images/pi_img.img
fastboot flash preloader_raw images/preloader_raw.img
fastboot flash scp_a images/scp.img
fastboot flash scp_b images/scp.img
fastboot flash spmfw_a images/spmfw.img 
fastboot flash spmfw_b images/spmfw.img
fastboot flash sspm_a images/sspm.img
fastboot flash sspm_b images/sspm.img 
fastboot flash tee_a images/tee.img
fastboot flash tee_b images/tee.img
fastboot flash vbmeta_vendor_a images/vbmeta_vendor.img
fastboot flash vbmeta_vendor_b images/vbmeta_vendor.img
fastboot flash vcp_a images/vcp.img
fastboot flash vcp_b images/vcp.img
fastboot flash vendor_boot_a images/vendor_boot.img
fastboot flash vendor_boot_b images/vendor_boot.img
fastboot flash super images/super.img
fastboot flash md1img_a images/md1img.img
fastboot flash md1img_b images/md1img.img
fastboot flash --disable-verity --disable-verification vbmeta_a images/vbmeta.img
fastboot flash --disable-verity --disable-verification vbmeta_b images/vbmeta.img
fastboot --disable-verity --disable-verification flash vbmeta_system_a images/vbmeta_system.img
fastboot --disable-verity --disable-verification flash vbmeta_system_b images/vbmeta_system.img
```
## 3. 设置默认网络
```
fastboot reboot
adb shell settings delete global captive_portal_http_url\
adb shell settings delete global captive_portal_https_url\
adb shell settings put global captive_portal_http_url http://www.google.cn/generate_204\
adb shell settings put global captive_portal_https_url https://www.google.cn/generate_204\
adb shell settings delete global captive_portal_http_url\
adb shell settings delete global captive_portal_https_url\
adb shell settings put global captive_portal_http_url http://www.google.cn/generate_204\
adb shell settings put global captive_portal_https_url https://www.google.cn/generate_204
```