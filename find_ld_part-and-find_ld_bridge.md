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

