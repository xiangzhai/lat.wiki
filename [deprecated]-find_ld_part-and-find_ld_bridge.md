`objdump -d /usr/gnemul/latx-x86_64/lib/x86_64-linux-gnu/ld-2.28.so` to find `_dl_relocate_object`, for example:

```
000000000000b920 <_dl_relocate_object>:
    b920:       55                      push   %rbp  
    b921:       49 89 fb                mov    %rdi,%r11
    b924:       48 89 e5                mov    %rsp,%rbp
    b927:       41 57                   push   %r15  
    b929:       41 56                   push   %r14  
    b92b:       41 55                   push   %r13  
    b92d:       41 54                   push   %r12  
    b92f:       41 89 d4                mov    %edx,%r12d
    b932:       53                      push   %rbx  
    b933:       48 81 ec d8 01 00 00    sub    $0x1d8,%rsp
    b93a:       81 e2 00 00 00 08       and    $0x8000000,%edx
    b940:       48 89 b5 48 fe ff ff    mov    %rsi,-0x1b8(%rbp)
    b947:       89 8d 3c fe ff ff       mov    %ecx,-0x1c4(%rbp)
    b94d:       75 15                   jne    b964 <_dl_relocate_object+0x44>
    b94f:       31 c0                   xor    %eax,%eax
    b951:       48 83 3d 67 bf 01 00    cmpq   $0x0,0x1bf67(%rip)        # 278c0 <_rtld_global_ro+0x1a0>
...
    bc15:       41 80 8b 1c 03 00 00    orb    $0x4,0x31c(%r11)                    ; all_part ins for debian begin
                ^--- all_part[j].ins[i].search
    bc1c:       04 
    bc1d:       48 83 bd 18 fe ff ff    cmpq   $0x0,-0x1e8(%rbp)
    bc24:       00 
    bc25:       0f 85 3d 14 00 00       jne    d068 <_dl_relocate_object+0x1748>
    bc2b:       49 83 bb 68 04 00 00    cmpq   $0x0,0x468(%r11)
    bc32:       00 
    bc33:       0f 85 e9 0a 00 00       jne    c722 <_dl_relocate_object+0xe02>
    bc39:       48 8d 65 d8             lea    -0x28(%rbp),%rsp                    ; all_part ins for debian end
    bc3d:       5b                      pop    %rbx                                ; searchpopret_part begin
    bc3e:       41 5c                   pop    %r12
    bc40:       41 5d                   pop    %r13
    bc42:       41 5e                   pop    %r14
    bc44:       41 5f                   pop    %r15
    bc46:       5d                      pop    %rbp
    bc47:       c3                      ret                                        ; searchpopret_part end
                ^--- _dl_relocate_object_end
...
```

Added `loadSoaddrFromMap` to debug `find_ld_bridge`, debug.patch:

```
diff --git a/target/i386/latx/context/elfloader.c b/target/i386/latx/context/elfloader.c
index 51404c3c10..221867e380 100755
--- a/target/i386/latx/context/elfloader.c
+++ b/target/i386/latx/context/elfloader.c
@@ -136,6 +136,7 @@ uintptr_t loadSoaddrFromMap(char * real_path)
         return 0;
     while(!feof(f)) {
         char* ret = fgets(buf, sizeof(buf), f);
+        printf_log(LOG_DEBUG, "%s", buf);
         (void)ret;
         if (strstr(buf, real_path)) {
             if (sscanf(buf, "%lx-%lx %*4s %lx ", &s, &e, &offset) == 3) {
diff --git a/target/i386/latx/context/myalign.c b/target/i386/latx/context/myalign.c
index 358b478a8d..5d9049a98f 100644
--- a/target/i386/latx/context/myalign.c
+++ b/target/i386/latx/context/myalign.c
@@ -2576,6 +2576,8 @@ static struct x86_ld_info *find_ld_bridge(void* info)
     }
     size_t file_len = st.st_size;
 
+    printf_log(LOG_DEBUG, "DEBUG: %s:%d ld_start: %p\n", __func__, __LINE__, ld_start);
+    loadSoaddrFromMap((char*)"DEBUG");
     uint8_t* fix_addr = (uint8_t *)(ld_start+0xbc15);
     if ((*(uint64_t *)fix_addr & 0xffffffffff00ffff) == 0x040000031c008041) {
         ret = malloc(sizeof(struct x86_ld_info));
```

Enable `KZT` to run testcase, for example:
```
$ LATX_KZT=1 ./latx-x86_64 /your/path/box64/tests/test01
```

To print proc maps:
```
DEBUG: find_ld_bridge:2579 ld_start: 0x550800c000
                                     ^--- load_bias  from  load_elf_image  in  linux-user/elfload.c
00010000-5500000000 ---p 00000000 00:00 0 
5500000000-5500004000 rwxp 00000000 00:00 0 
5500004000-5500008000 rw-p 00000000 00:00 0 
5500008000-5501008000 ---p 00000000 00:00 0 
5501008000-550780c000 ---p 00000000 00:00 0 
550780c000-550800c000 rw-p 00000000 00:00 0 
550800c000-5508010000 r--p 00000000 00:00 0 
                                                                         ; guest x86_64 world
5508010000-5508028000 r--p 00004000 08:07 7485790                        /usr/gnemul/latx-x86_64/lib/x86_64-linux-gnu/ld-2.28.so
^--- 0x5508017c15  in the range of  [5508010000, 5508028000]
5508028000-550802c000 r-xp 00000000 00:00 0 
550802c000-5508030000 r--p 00020000 08:07 7485790                        /usr/gnemul/latx-x86_64/lib/x86_64-linux-gnu/ld-2.28.so
5508030000-5508038000 rw-p 00000000 00:00 0 
5508038000-550807c000 ---p 00000000 00:00 0 
550807c000-5508080000 r--p 00000000 00:00 0 
5508080000-5508088000 rw-p 00000000 00:00 0 
5508088000-7000000000 ---p 00000000 00:00 0 
7f80000000-7f8121c000 r-xp 00000000 08:07 3048688                        /home/zhaixiang/repo/lat/build64-dbg/latx-x86_64
7f81220000-7f8127c000 r--p 0121c000 08:07 3048688                        /home/zhaixiang/repo/lat/build64-dbg/latx-x86_64
7f8127c000-7f812e0000 rw-p 01278000 08:07 3048688                        /home/zhaixiang/repo/lat/build64-dbg/latx-x86_64
7f812e0000-7f834b8000 rw-p 00000000 00:00 0 
7f88484000-7f88518000 rw-p 00000000 00:00 0                              [heap]
ffac000000-ffcc000000 rw-p 00000000 00:00 0                              ; code_gen_buffer world
ffcc000000-ffebffc000 rwxp 00000000 00:00 0 
ffebffc000-ffec000000 ---p 00000000 00:00 0 
ffec000000-ffec024000 rw-p 00000000 00:00 0 
ffec024000-fff0000000 ---p 00000000 00:00 0 
fff2c54000-fff2d58000 rw-p 00000000 00:00 0 
fff2d58000-fff2dc4000 r--s 00000000 08:07 3059846                        /home/zhaixiang/.cache/latx/+usr+gnemul+latx-x86_64+lib+x86_64-linux-gnu+ld-2.28.so.aot2
fff2dc4000-fff2ecc000 rw-p 00000000 00:00 0 
fff2ecc000-fff2ed0000 ---p 00000000 00:00 0 
fff2ed0000-fff36f8000 rw-p 00000000 00:00 0 
                                                                         ; native LoongArch64 world
fff36f8000-fff3740000 r-xp 00000000 08:07 7610177                        /usr/lib/loongarch64-linux-gnu/libpcre.so.3.13.3
...
fff4004000-fff4008000 r--s 00000000 08:07 3059844                        /home/zhaixiang/.cache/latx/+home+zhaixiang+repo+box64+tests+test01.aot2
...
fffb860000-fffb884000 rw-p 00000000 00:00 0                              [stack]
fffe0e4000-fffe0e8000 r--p 00000000 00:00 0                              [vvar]
fffe0e8000-fffe0ec000 r-xp 00000000 00:00 0                              [vdso]
fffe0e8000-fffe0ec000 r-xp 00000000 00:00 0                              [vdso]
debug find ld so 0x5508017c15 reg = 11

```

References:

*  https://github.com/ASUKA39/glibc-ld-so/blob/main/README.md