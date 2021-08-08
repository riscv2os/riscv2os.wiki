# xv7: mmap 共用記憶體

程式來源 -- https://blog.mky.moe/mit6828/9-lab09/

## 執行結果

```
$ make qemu
...
qemu-system-riscv64 -machine virt -bios none -kernel kernel/kernel -m 128M -smp 3 -nographic -drive file=fs.img,if=none,format=raw,id=x0 -device virtio-blk-device,drive=x0,bus=virtio-mmio-bus.0 -netdev user,id=net0,hostfwd=udp::29772-:2000 -object filter-dump,id=net0,netdev=net0,file=packets.pcap -device e1000,netdev=net0,bus=pcie.0

xv6 kernel is booting

virtio disk init 0
hart 2 starting
hart 1 starting
init: starting sh
$ ls
.              1 1 1024
..             1 1 1024
README         2 2 2025
xargstest.sh   2 3 99
cat            2 4 24152
echo           2 5 23016
forktest       2 6 13344
grep           2 7 27496
init           2 8 23768
kill           2 9 22992
ln             2 10 22968
ls             2 11 26392
mkdir          2 12 23104
rm             2 13 23088
sh             2 14 42040
stressfs       2 15 24016
usertests      2 16 121464
wc             2 17 25280
zombie         2 18 22504
nettests       2 19 36344
cowtest        2 20 30312
uthread        2 21 28888
call           2 22 23048
testsh         2 23 40848
kalloctest     2 24 27664
bcachetest     2 25 30432
alloctest      2 26 26632
bigfile        2 27 24712
mmaptest       2 28 34152
console        3 29 0
$ mmaptest
mmap_test starting
mmap_test OK
fork_test starting
fork_test OK
mmaptest: all tests succeeded

```
