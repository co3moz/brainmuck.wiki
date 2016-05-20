input: <br>
output: `30 * 20 = 600`

```assembly
MUL: db " * ", 0 
EQUALS: db " = ", 0
A: db 30
B: db 20
mov r0, $A
mov r0, @r0
call $WRITE_NUMBER
mov r1, r0
mov r0, $MUL
call $WRITE
mov r0, $B
mov r0, @r0
call $WRITE_NUMBER
mul r0, r1
mov r1, r0
mov r0, $EQUALS
call $WRITE
mov r0, r1
call $WRITE_NUMBER
```