# xv6: 磁碟驅動與 virtio 交互協議

## 參考

* [virtio详细介绍和1.1新功能](https://zhuanlan.zhihu.com/p/361918197)
* [virtio: Towards a De-Facto Standard For Virtual I/O Devices (PDF)](https://ozlabs.org/~rusty/virtio-spec/virtio-paper.pdf), Rusty Russell, IBM OzLabs
* [什麼是QEMU ? 什麼是KVM ? 什麼是QEMU-KVM?](https://hosomikai317.blogspot.com/2018/07/qemu-kvm-qemu-kvm.html)
    * KVM實際是linux內核提供的虛擬化架構，可將內核直接充當hypervisor來使用。KVM本身不實現任何模擬，僅僅是暴露了一個/dev/kvm接口，這個接口可被宿主機用來主要負責vCPU的創建，虛擬內存的地址空間分配，vCPU寄存器的讀寫以及vCPU的運行。在QEMU-KVM中，KVM運行在內核空間，QEMU運行在用户空間，實際模擬創建、管理各種虛擬硬件，KVM加上QEMU後就是完整意義上的服務器虛擬化。QEMU-KVM具有兩大作用 1. 提供對cpu，內存（KVM負責），IO設備（QEMU負責）的虛擬 2. 對各種虛擬設備的創建，調用進行管理（QEMU負責）

## 簡介

作業系統 (例如 xv6) 在 Hypervisor (例如 qemu) 中執行，xv6 的驅動程式 driver (virtio_disk.c) 會使用 virtio 協定與 qemu 中模擬出的硬碟 device 溝通。

driver 和 device 是生產者/消費者模式， driver 生產資料，寫入記憶體，device 消費資料，從記憶體中讀取。

1. Doorbell: xv6 driver 寫入特定記憶體，要求 qemu device 讀取資料區塊
2. 中斷: qemu device 讀完後發中斷給 xv6，讓 xv6 來取回 (消費) 資料。 

在生產者/消費者模式中，需要一個環狀佇列 (Circular Queue)，在 virtio 裡稱為 virtqueue 或 vring，其資料結構如下：

virtio.h

```cpp

// a single descriptor, from the spec.
struct virtq_desc {
  uint64 addr;
  uint32 len;
  uint16 flags;
  uint16 next;
};
#define VRING_DESC_F_NEXT  1 // chained with another descriptor
#define VRING_DESC_F_WRITE 2 // device writes (vs read)

// the (entire) avail ring, from the spec.
struct virtq_avail {
  uint16 flags; // always zero
  uint16 idx;   // driver will write ring[idx] next
  uint16 ring[NUM]; // descriptor numbers of chain heads
  uint16 unused;
};

// one entry in the "used" ring, with which the
// device tells the driver about completed requests.
struct virtq_used_elem {
  uint32 id;   // index of start of completed descriptor chain
  uint32 len;
};

struct virtq_used {
  uint16 flags; // always zero
  uint16 idx;   // device increments when it adds a ring[] entry
  struct virtq_used_elem ring[NUM];
};

```

## 運作方式

1. 初始化： xv6 分配 vring，告訴 qemu vring 的位址。
2. 交互： Virtio 的三種交互模式，分別是 PCI (主機)，MMIO (嵌入式) 與 Channel I/O (很少見)，以下以 xv6 的 virtio 為例

virtio_disk.c

```
static struct disk {
  // the virtio driver and device mostly communicate through a set of
  // structures in RAM. pages[] allocates that memory. pages[] is a
  // global (instead of calls to kalloc()) because it must consist of
  // two contiguous pages of page-aligned physical memory.
  char pages[2*PGSIZE];

  // pages[] is divided into three regions (descriptors, avail, and
  // used), as explained in Section 2.6 of the virtio specification
  // for the legacy interface.
  // https://docs.oasis-open.org/virtio/virtio/v1.1/virtio-v1.1.pdf
  
  // the first region of pages[] is a set (not a ring) of DMA
  // descriptors, with which the driver tells the device where to read
  // and write individual disk operations. there are NUM descriptors.
  // most commands consist of a "chain" (a linked list) of a couple of
  // these descriptors.
  // points into pages[].
  struct virtq_desc *desc;

  // next is a ring in which the driver writes descriptor numbers
  // that the driver would like the device to process.  it only
  // includes the head descriptor of each chain. the ring has
  // NUM elements.
  // points into pages[].
  struct virtq_avail *avail;

  // finally a ring in which the device writes descriptor numbers that
  // the device has finished processing (just the head of each chain).
  // there are NUM used ring entries.
  // points into pages[].
  struct virtq_used *used;

  // our own book-keeping.
  char free[NUM];  // is a descriptor free?
  uint16 used_idx; // we've looked this far in used[2..NUM].

  // track info about in-flight operations,
  // for use when completion interrupt arrives.
  // indexed by first descriptor index of chain.
  struct {
    struct buf *b;
    char status;
  } info[NUM];

  // disk command headers.
  // one-for-one with descriptors, for convenience.
  struct virtio_blk_req ops[NUM];
  
  struct spinlock vdisk_lock;
  
} __attribute__ ((aligned (PGSIZE))) disk;
```