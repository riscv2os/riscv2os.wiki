# xv6: 分頁表長怎樣？如何運作？

xv6 是 64 位元的作業系統，分頁表採用 SV39 格式 (而非 32 位元的 SV32 格式)，如圖 3.2 所示

![](./img/Figure3.2.png)

其對應的資料結構宣告如下：

kernel/riscv.h

```cpp

typedef uint64 pte_t;
typedef uint64 *pagetable_t; // 512 PTEs

```

分頁表會存在 TLB 中，可以透過寫入 SATP 載入分頁表：

```cpp
// use riscv's sv39 page table scheme.
#define SATP_SV39 (8L << 60)

#define MAKE_SATP(pagetable) (SATP_SV39 | (((uint64)pagetable) >> 12))

// supervisor address translation and protection;
// holds the address of the page table.
static inline void 
w_satp(uint64 x)
{
  asm volatile("csrw satp, %0" : : "r" (x));
}

static inline uint64
r_satp()
{
  uint64 x;
  asm volatile("csrr %0, satp" : "=r" (x) );
  return x;
}

```

然後透過 sfence.vma zero, zero 指令清除分頁表。

```cpp

// flush the TLB.
static inline void
sfence_vma()
{
  // the zero, zero means flush all TLB entries.
  asm volatile("sfence.vma zero, zero");
}
```