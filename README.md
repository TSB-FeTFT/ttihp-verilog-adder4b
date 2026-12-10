# 4-bit Registered Adder

This ICM 2026 workshop project integrates a four-bit registered adder into the Tiny Tapeout IHP interface. It adds two unsigned four-bit operands and a carry-in to produce a five-bit result. The inputs are sampled on one rising clock edge and the sum is registered on the next.

See [the project documentation](docs/info.md) for the GPIO map and test procedure.

## Local RTL simulation

In an environment with Icarus Verilog and the packages in [test/requirements.txt](test/requirements.txt), run the following.

```sh
cd test
make -B
python -m cocotb_tools.check_results results.xml
```

This runs the eight workshop test vectors at a 25 ns clock period and writes `tb.fst`.

## Attribution

The original adder RTL and Cocotb test are by Juan Sebastian Moya-Baquero for the ICM 2026 Open-Source IC Design Workshop. They are reused here from the [instructor's example](https://github.com/juansebastian-moya/ttihp-verilog-adder4b/tree/407549d0de8630a793bfd4391031f8a9316a766a). The repository uses the [official Tiny Tapeout IHP Verilog template](https://github.com/TinyTapeout/ttihp-verilog-template) and its [Apache 2.0 license](LICENSE).
