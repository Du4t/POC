## Description

stack-buffer-overflow has occurred when running program giftool in function main at giftool.c:245



## Version

```
commit a8e3114a81f0987a61d06a41c99fd7cc2d58232c (HEAD -> master, origin/master, origin/HEAD)
Author: Eric S. Raymond <esr@thyrsus.com>
Date:   Thu Jun 11 06:01:15 2026 -0400

    NEWS update.


```



## Steps to reproduce

```
$  git clone https://git.code.sf.net/p/giflib/code
$ make -C code -j CFLAGS="-fsanitize=address -fno-sanitize-recover=all -g" LDFLAGS="-fsanitize=address" giftool
$ ./code/giftool < ./gift_c2_2049_frames.gif
```

```
=================================================================
==323241==ERROR: AddressSanitizer: stack-buffer-overflow on address 0x7ffddf831b60 at pc 0x559d897a8c6c bp 0x7ffddf82e980 sp 0x7ffddf82e970
WRITE of size 4 at 0x7ffddf831b60 thread T0
    #0 0x559d897a8c6b in main /home/du4t/Documents/VulnMining/reports/vulns/hasReport/Vuln-33-giflib-giftool-selected-stack-overflow/code/giftool.c:245
    #1 0x7f9401e29d8f in __libc_start_call_main ../sysdeps/nptl/libc_start_call_main.h:58
    #2 0x7f9401e29e3f in __libc_start_main_impl ../csu/libc-start.c:392
    #3 0x559d897a7644 in _start (/home/du4t/Documents/VulnMining/reports/vulns/hasReport/Vuln-33-giflib-giftool-selected-stack-overflow/code/giftool+0x3644)

Address 0x7ffddf831b60 is located in stack of thread T0 at offset 12640 in frame
    #0 0x559d897a7e47 in main /home/du4t/Documents/VulnMining/reports/vulns/hasReport/Vuln-33-giflib-giftool-selected-stack-overflow/code/giftool.c:113

  This frame has 8 object(s):
    [48, 52) 'ErrorCode' (line 121)
    [64, 80) 'gcb' (line 267)
    [96, 112) 'gcb' (line 281)
    [128, 144) 'gcb' (line 582)
    [160, 176) 'gcb' (line 594)
    [192, 208) 'gcb' (line 606)
    [224, 4320) 'operations' (line 116)
    [4448, 12640) 'selected' (line 118) <== Memory access at offset 12640 overflows this variable
HINT: this may be a false positive if your program uses some custom stack unwind mechanism, swapcontext or vfork
      (longjmp and C++ exceptions *are* supported)
SUMMARY: AddressSanitizer: stack-buffer-overflow /home/du4t/Documents/VulnMining/reports/vulns/hasReport/Vuln-33-giflib-giftool-selected-stack-overflow/code/giftool.c:245 in main
Shadow bytes around the buggy address:
  0x10003befe310: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
  0x10003befe320: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
  0x10003befe330: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
  0x10003befe340: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
  0x10003befe350: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
=>0x10003befe360: 00 00 00 00 00 00 00 00 00 00 00 00[f3]f3 f3 f3
  0x10003befe370: f3 f3 f3 f3 f3 f3 f3 f3 f3 f3 f3 f3 f3 f3 f3 f3
  0x10003befe380: f3 f3 f3 f3 f3 f3 f3 f3 f3 f3 f3 f3 00 00 00 00
  0x10003befe390: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
  0x10003befe3a0: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
  0x10003befe3b0: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
Shadow byte legend (one shadow byte represents 8 application bytes):
  Addressable:           00
  Partially addressable: 01 02 03 04 05 06 07 
  Heap left redzone:       fa
  Freed heap region:       fd
  Stack left redzone:      f1
  Stack mid redzone:       f2
  Stack right redzone:     f3
  Stack after return:      f5
  Stack use after scope:   f8
  Global redzone:          f9
  Global init order:       f6
  Poisoned by user:        f7
  Container overflow:      fc
  Array cookie:            ac
  Intra object redzone:    bb
  ASan internal:           fe
  Left alloca redzone:     ca
  Right alloca redzone:    cb
  Shadow gap:              cc
==323241==ABORTING

```



## POC

https://github.com/Du4t/POC/blob/main/giflib/gift_c2_2049_frames.gif


## Impact

Potentially causing DoS
