# C 語言的設計理念

## 簡介

C 語言詭譎刁鑽卻大獲成功，想要學好 C 語言，應該理解其設計理念。

由於 C 語言是 Dennis Richie 與 UNIX 發明者 Ken Thompson 合作一起建構出來的，想了解 C 語言的歷史，就得連 UNIX 一起看。

C 語言的優勢和缺點是綁在一起的，其特性如下：

1. 速度快，很快，非常快。(優點：快，缺點：錯誤處理很差)
2. 沒有垃圾蒐集機制 (Garbage Collection)，分配記憶體得自行回收。(優點：快，缺點：麻煩又容易出錯)
3. 有指標 (用來儲存記憶體位址)，可透過指標存取任何記憶體。(優點：低階存取，缺點：指標會亂指)
4. 編譯式 (非解譯式) (優點：執行快，缺點：需要花時間編譯)

由於上述特性，C 語言適合《底層運作》，但是卻不太適合寫《高層應用》，舉例而言：

1. C 語言很適合寫《作業系統、虛擬機、編譯器、組譯器》等等系統軟體。
2. 作業系統通常用 C 語言寫出來，所以 C 語言進行系統呼叫特別親切。
3. C 語言用在寫高層應用，像是《手機 APP/網頁網站/視窗程式》等領域，語法會較繁瑣且容易出錯。

所以，學習 C 語言，通常就是為了寫《底層的系統程式》，而非《高層的應用程式》。

> 話說，執行很快的語言不是只有 C 語言，早期的語言像是 Fortran, Cobol, Pascal 等都執行很快。特別是 Pascal，不只執行快，特別設計的語法讓編譯奇快無比，但或許是歷史機緣不夠，也沒有提供像指標這樣的機制可以不透過組合語言就進行記憶體映射輸出入，又沒有發展出像 UNIX 這樣影響廣泛的作業系統，所以後來在與 C 語言的競爭中敗下陣來，目前使用者已經不多了。

## 技術特性

接著，讓我們用程式碼來講解一下 C 語言之所以崛起的一些技術特徵，這些特徵也都是優缺點綁在一起的，難以分開。

首先，看看 C 語言最重要的特徵 -- 那就是指標。

以下程式碼片段，執行完後 ch 會變成 'b'

```cpp
char ch = 'a';
char *p = &ch;
*p = 'b';
```

這是因為 p 儲存了 ch 的位址，於是 *p='b' 就是把 ch 那格記憶體設成 'b'。

如果我們改一下程式碼，變成下列這樣：

```cpp
char *p = 100;
*p = 'b';
```

這樣的程式碼，有可能會當掉 (造成 segmentation fault, core dump)，也有可能可以執行。

因為指標 p 設為 100， *p = 'b' 就代表要在記憶體位址 100 的那格寫入 'b' 字元，但是記憶體位址 100 的地方，有可能是《其他程式的區域，或者是作業系統區域，或者是透過 MMU映射的某分頁，該分頁可能有程式或資料，或者根本不存在 ...》。

所以這樣的程式是很危險的，指標亂指所造成的危害，是 C 語言 bug 之所以很多的原因！

但是，C 語言為何要允許指標亂指呢？不能約束一下嗎？

答案是，約束指標亂指的行為，除了會造成執行效能下降 (必須插入程式碼做邊界檢查) ，也會造成 C 語言很難被用來寫《嵌入式系統或作業系統》之類的程式。

讓我們用 mini-riscv-os 的一段程式碼來說明 C 語言在嵌入式系統的用法。

```cpp
#include <stdint.h>

#define UART        0x10000000
#define UART_THR    (uint8_t*)(UART+0x00) // THR:transmitter holding register
#define UART_LSR    (uint8_t*)(UART+0x05) // LSR:line status register
#define UART_LSR_EMPTY_MASK 0x40          // LSR Bit 6: Transmitter empty; both the THR and LSR are empty

int lib_putc(char ch) {
	while ((*UART_LSR & UART_LSR_EMPTY_MASK) == 0);
	return *UART_THR = ch;
}

void lib_puts(char *s) {
	while (*s) lib_putc(*s++);
}

int os_main(void)
{
	lib_puts("Hello OS!\n");
	while (1) {}
	return 0;
}
```



