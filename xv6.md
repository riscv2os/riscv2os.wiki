# RISC-V 處理器上的 xv6 作業系統閱讀筆記 

0. [xv6: 在 RISCV 上從頭設計 C+UNIX 之路](xv6c2unix)
1. [xv6: 理解檔案表 -- 從 cat.c 的 write() 指令開始追蹤](xv6CatWrite)
2. [xv6: 理解檔案系統結構 -- 從 cat.c 的 open() 指令開始追蹤](xv6CatRead)
3. [xv6: 核心 kernel -- 從 entry.S 開始追蹤](xv6Kernel)
4. [xv6: 使用者行程 -- 從 init 開始追蹤 fork+exec](xv6ForkExec)
5. [xv6: 中斷 Interrupt (Trap)](xv6Trap)
6. [xv6: 記憶體管理單元 mmu -- 分頁表的使用](xv6Mmu)
7. [xv6: 平行與鎖 lock -- 多核心的控管](xv6Lock)
8. [xv6: 磁碟驅動與 virtio 交互協議](xv6Disk)
9. [xv6: 記憶體分配與管理](xv6Memory)
10. [xv6: 行程的記憶體管理](xv6ProcessMemory)

## 問題

1. [xv6: 當存取的分頁未載入時 (page fault) 時，會發生甚麼事？](xv6PageFault)