# RISC-V 處理器上的 xv6 作業系統閱讀筆記 

## 書

* 英文版 -- https://pdos.csail.mit.edu/6.828/2020/xv6/book-riscv-rev1.pdf
    * 中文翻譯 -- http://xv6.dgs.zone/

## 教學影片

* https://www.youtube.com/user/hhp3/playlists
    * [hhp3:The xv6 kernel](https://www.youtube.com/playlist?list=PLbtzT1TYeoMhTPzyTZboW_j7TPAnjv9XB)

## 學習筆記

* [xv6: 前言 -- 在 RISCV 上從頭設計 C+UNIX 之路](xv6c2unix)
* [xv6: 行程 -- 核心 kernel -- 從 entry.S 開始追蹤](xv6Kernel)
* [xv6: 行程 -- 從 init 開始追蹤 fork+exec](xv6ForkExec)
* [xv6: 檔案 -- 理解檔案表 -- 從 cat.c 的 write() 指令開始追蹤](xv6CatWrite)
* [xv6: 檔案 -- 理解檔案系統結構 -- 從 cat.c 的 open() 指令開始追蹤](xv6CatRead)
* [xv6: 中斷 -- Interrupt (Trap)](xv6Trap)
* [xv6: 通訊 -- 平行與鎖 lock -- 多核心的控管](xv6Lock)
* [xv6: 輸出入 -- 磁碟驅動與 virtio 交互協議](xv6Disk)
* [xv6: 記憶體 -- 分頁表與 MMU](xv6Mmu)

## 問答 (Q&A)

* [xv6: 行程 -- 四核心的處理器，會有多少個 kernel 在跑？](xv6Kernel4Core)
* [xv6: 行程 -- 行程的資料結構](xv6ProcessControlBlock)
* [xv6: 行程 -- 呼叫 read() 時，行程會中斷換別人嗎？](xv6ReadYield)
* [xv6: 行程 -- 彈跳床如何切換分頁表？](xv6Trampoline)
* [xv6: 行程 -- 時間中斷時，會發生甚麼事？](xv6TimerInterrupt)
* [xv6: 記憶體 -- 當存取的分頁未載入時 (page fault) 時，會發生甚麼事？](xv6PageFault)
* [xv6: 同步 -- 旋轉鎖如何實作？](xv6SpinLock)
* [xv6: 同步 -- 如何設計才不會發生死結？](xv6DeadlockAvoid)
* [xv6: 檔案 -- superblock 是甚麼？如何用來組織檔案系統？](xv6SuperBlock)
* [xv6: 檔案 -- inode 是甚麼？如何用來儲存檔案？](xv6Inode)
* [xv6: 檔案 -- UNIX 是如何做到一切皆檔案的？](xv6Ftable)

## 不重要

* [xv6: 記憶體 -- 記憶體分配與管理](xv6Memory)
* [xv6: 記憶體 -- 行程的記憶體管理](xv6ProcessMemory)
* [xv6: 行程 -- 系統呼叫時，是如何切入核心模式，又如何切回來的？](xv6SysTrap)
* [xv6: 記憶體 -- 記憶體映射配置 (User & Kernel Space)](xv6MemoryMap)


