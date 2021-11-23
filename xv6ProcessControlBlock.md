# xv6: 行程控制區 Process Control Block (PCB) 如何被使用?

行程的資訊記錄在 proc.h 的 struct proc 當中，包含 context 內文與 pagetable 分頁表。

kernel/proc.h

```cpp

enum procstate { UNUSED, USED, SLEEPING, RUNNABLE, RUNNING, ZOMBIE }; // 行程狀態

// Per-process state
struct proc { // 行程結構
  struct spinlock lock;

  // p->lock must be held when using these:
  enum procstate state;        // Process state (行程狀態)
  void *chan;                  // If non-zero, sleeping on chan (等待 channel)
  int killed;                  // If non-zero, have been killed (行程已死)
  int xstate;                  // Exit status to be returned to parent's wait (exit 的返回值)
  int pid;                     // Process ID (行程代號)

  // proc_tree_lock must be held when using this:
  struct proc *parent;         // Parent process (父行程)

  // these are private to the process, so p->lock need not be held.
  uint64 kstack;               // Virtual address of kernel stack (該行程的核心堆疊)
  uint64 sz;                   // Size of process memory (bytes) (該行程的記憶體大小)
  pagetable_t pagetable;       // User page table (該行程的分頁表)
  struct trapframe *trapframe; // data page for trampoline.S (該行程的彈跳床)
  struct context context;      // swtch() here to run process (該行程的內文)
  struct file *ofile[NOFILE];  // Open files (該行程打開的檔案表)
  struct inode *cwd;           // Current directory (該行程的目前工作目錄)
  char name[16];               // Process name (debugging) (該行程的名稱)
};

```

除了行程原本的堆疊之外，還有一個核心堆疊 kstack，可以在進入 kernel 時儲存一些資料在核心堆疊區。




