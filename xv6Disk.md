# xv6: 磁碟驅動與 virtio

## 參考

* [virtio详细介绍和1.1新功能](https://zhuanlan.zhihu.com/p/361918197)
* [virtio: Towards a De-Facto Standard For Virtual I/O Devices (PDF)](https://ozlabs.org/~rusty/virtio-spec/virtio-paper.pdf), Rusty Russell, IBM OzLabs

## 簡介

作業系統 (例如 xv6) 在 Hypervisor (例如 qemu) 中執行，xv6 的驅動程式 driver (virtio_disk.c) 會使用 virtio 協定與 qemu 中模擬出的硬碟 device 溝通。

driver 和 device 是生產者/消費者模式， driver 生產資料，寫入記憶體，device 消費資料，從記憶體中讀取。





