**Aim**: Build Xor gate using Nand gates

| A | B | Y = A ⊕ B |
|---|---|-----------|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

Nand gate is a universal gate. To find the implementation of Xor gate using Nand gate, I take the double complement of aXORb, which then gives me how i should represent my inputs. 

I know that an XOR gate is defined as AB' +A'B. Once I implemented XOR gate using simple AND, OR gates, I tried to convert these AND, OR gates into Nand gates. This can be done as A'=(A.A)'. A+B=(A'.B')'  . All of these can be proved using De Morgans Law.

I initially made a mistake of using ordinary AND gates instead of NAND gates in the coversion process as I was new to logisim. I then realised this mistake and then rectified it.  