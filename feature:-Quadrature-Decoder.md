# Objective
This branch is for developing the initial quadrature decoder module. This verilog module has two input wires, the A and B quadrature channels, an input clock signal, and a 32-bit output register. The module performs quadrature decoding and increments/decrements a 32-bit register accordingly. On startup, the register is initialized to zero, allowing both positive and negative increment counting to be supported.

# Inputs
* A - The A channel of the quadrature input
* B - The B channel of the quadrature input
* clk - The input clock signal running all of the digital logic

# Outputs
* enc_count - The 32-bit register containing the current encoder count.

# Reference Material
* [http://www.fpga4fun.com/QuadratureDecoder.html](http://www.fpga4fun.com/QuadratureDecoder.html)