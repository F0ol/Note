tag: #qemu

##### 创建虚拟硬盘

`qeme-img create -f qcow2 os.qcow2 100G`

> `qemu-img` 是创建、转换、修改磁盘映像的工具，我们可以用它非常方便的转换虚拟磁盘格式
##### 启动命令 example.sh

```bash
qemu-system-x86_64 \
    -hda /path/os.qcow2 \ #盘符
#   -cdrom /path/os.ISO \ #镜像路径
    -boot d \             #启动方式boot
    -m 8192 \             #分配内存大小
    -cpu host \           #cpu分配，接近主机性能
    -enable-kvm \         #允许硬件加速
    -net user \           #用户网络模式
    -net nic
```
