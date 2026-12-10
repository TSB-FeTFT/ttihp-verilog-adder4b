## How it works

The four-bit registered adder computes the unsigned sum of A, B, and a carry-in. One rising clock edge captures the inputs. The next rising edge registers the four sum bits and the carry-out. Holding `rst_n` low across a rising edge clears the input and output registers.

The design targets IHP SG13CMOS5L and a 40 MHz clock with a period of 25 ns.

## How to test

| Port | Signal |
| --- | --- |
| `ui_in[3:0]` | A |
| `ui_in[7:4]` | B |
| `uio_in[0]` | Carry-in |
| `uo_out[3:0]` | Sum |
| `uo_out[4]` | Carry-out |

1. Set `rst_n` low and apply at least one rising clock edge.
2. Set `rst_n` high and set A, B, and carry-in.
3. Apply two rising clock edges and read the sum and carry-out.

For A = 15, B = 15, and carry-in = 1, the sum is 15 and carry-out is 1, for a total of 31. The Cocotb test checks reset and the eight workshop input cases.

## External hardware

The Tiny Tapeout demo board can supply the clock, drive the inputs, and read the outputs.

## Attribution

The original adder RTL and test vectors are from Juan Sebastian Moya-Baquero's [ICM 2026 workshop example](https://github.com/juansebastian-moya/ttihp-verilog-adder4b/tree/407549d0de8630a793bfd4391031f8a9316a766a).
