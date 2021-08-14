# seL4 嵌入式作業系統

## 簡介

seL4 是衍生自 [L4 的微核心作業系統](https://zh.wikipedia.org/wiki/L4%E5%BE%AE%E5%86%85%E6%A0%B8%E7%B3%BB%E5%88%97) ， 而 L4 則衍生自 [L3](https://zh.wikipedia.org/wiki/L3%E5%BE%AE%E5%85%A7%E6%A0%B8)。

L3/L4 都是 [Jochen Liedtke](https://en.wikipedia.org/wiki/Jochen_Liedtke) 所創建的，因為 Jochen Liedtke 認為微核心作業系統不必然是沒效率的，但是第一代的微核心作業系統 MACH 的效能不太好。

MACH 是美國《卡內基梅隆大學》所開發的微核心作業系統，企圖用微核心技術替代 UNIX 作業系統，但最後沒有成功，不過卻成了《微核心的共同祖先》。

Jochen Liedtke 在 1988 年創建了 L3 ，L3 有一個很高效的行程間通訊 (IPC, Interprocess Communication) 機制，並在 Technischer Überwachungsverein 這個機構使用了好幾年，證明效率和安全性都還不錯。

在 L3 當中，一次系統呼叫的時間比 Unix 所花費的一半還少，但是 MACH 的一次系統呼叫花費時間卻是 UNIX 的五倍。

即便效率已經很好了，但是 Jochen Liedtke 還是不夠滿意，因為他知道 L3 所承襲的 MACH 機制還有很多無效率之處，為了榨乾每一滴效能，他重新設計出了 L4 作業系統，除了引入更高效的設計之外，整個核心全部使用組合語言打造。

後來 University of Karlsruhe,



* seL4 嵌入式作業系統 -- https://sel4.systems/
    * 支援 RISC-V -- https://github.com/seL4/seL4/tree/master/src/arch/riscv
    * Tutorial -- https://docs.sel4.systems/Tutorials/
    * 白皮書 -- https://sel4.systems/About/seL4-whitepaper.pdf
    * https://docs.sel4.systems/projects/sel4test/

