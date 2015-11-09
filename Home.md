Fibonacci LFSR

here, we have following functionality of signals:

### Registers
r0, r1, r2, r3
those signals are simple memory registers - D type Flip Flops, they save the value on rising edge of clock. 

### Feedback
f0, f1, f2, f3
for example, if "f0" is 1 it will propagate the value of r0 towards the xor1 gate. if "f0" is 0 - it will send 0 to xor1 gate.
if "f1" is 1 it will propagate the value of r1 towards the xor2 gate. if "f1" is 0 - it will send 0 to xor2 gate.

### Seed & Reset
SEEDS (meaning s0,s1,s2,s3)
Seed is the default starting value of registers r0, r1, r2, r3. LFSR gets this values on reset.

### XOR gates
xor1, xor2, xor3 /or/ xor_values(1), xor_values(2), xor_values(3)
for example: on xor1 : 
if f0 and f1 both are 1, xor1 is (r1 XOR r0)
if f0 = 1, f1 = 0, xor1 is r0
if f0 = 0, f1 = 1, xor1 is r1

![LFSR block  diagram](http://i.imgur.com/O1W8nIw.png)Welcome to the vhdl_lfsr wiki!
