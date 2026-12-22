<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Sharifi-Reza/Sharifi-Reza/main/assets/banner-dark.svg">
  <img src="https://raw.githubusercontent.com/Sharifi-Reza/Sharifi-Reza/main/assets/banner-light.svg" alt="Mohammadreza Sharifi. Digital design, computer architecture, ML on hardware. Electrical Engineering, Sharif University of Technology." width="100%">
</picture>

I study electronics at Sharif University of Technology. I design digital hardware in Verilog and take it from idea to tested design, and most of my projects sit where circuits, processors and neural networks meet.

## Featured: INT8 systolic array accelerator

**[int8-systolic-accelerator](https://github.com/Sharifi-Reza/int8-systolic-accelerator)** is a matrix-multiplication accelerator in Verilog whose array size is a parameter. It runs a quantized MNIST network, and every sum matches a NumPy reference bit for bit.

| Utilization, 8 × 8 array | Cycles per image | Gap to the analytical model | INT8 accuracy | Clock, 45 nm pre-layout |
| :---: | :---: | :---: | :---: | :---: |
| **95.2%** | **216.5** | **0.03%** | **97.5%** | **789 MHz** |

## Projects

**Processors and digital design**

| Project | What it is |
| --- | --- |
| [multi-cycle-mips](https://github.com/Sharifi-Reza/multi-cycle-mips) | 32-bit MIPS processor in Verilog with an FSM controller, procedure calls and a sequential multiplier |
| [single-cycle-mips](https://github.com/Sharifi-Reza/single-cycle-mips) | The single-cycle version, tested with an insertion-sort program |
| [Fractional_N_Divider_GitHub](https://github.com/Sharifi-Reza/Fractional_N_Divider_GitHub) | Programmable clock divider checked at RTL and gate level. Team project, I focused on verification |

**Performance and embedded systems**

| Project | What it is |
| --- | --- |
| [Architecture-Aware-Matrix-Multiplication-Optimization](https://github.com/Sharifi-Reza/Architecture-Aware-Matrix-Multiplication-Optimization) | Matrix multiplication in C made about 114× faster with cache blocking, AVX and OpenMP |
| [monitoring-system-orangepi](https://github.com/Sharifi-Reza/monitoring-system-orangepi) | Security camera system on an Orange Pi with a hand-written HTTPS server in C, MQTT and SQLite |

**Machine learning and software**

| Project | What it is |
| --- | --- |
| [Sign-Language-Recognition-with-CNNs](https://github.com/Sharifi-Reza/Sign-Language-Recognition-with-CNNs--Architecture-Study-Transfer-Learnin) | A 243k-parameter CNN reaches 98.7%, against 99.7% for a ResNet18 with 46× more parameters |
| [cardio-visualization](https://github.com/Sharifi-Reza/cardio-visualization) · [cardio-detector](https://github.com/Sharifi-Reza/cardio-detector) | Cleaning, exploring and modelling a cardiovascular health dataset |
| [phase2_oop](https://github.com/Sharifi-Reza/phase2_oop) | Circuit simulator in C++ with a schematic editor. Built with [Bahar004](https://github.com/Bahar004) |

## Tools

**Hardware:** Verilog, SystemVerilog, cocotb, Icarus Verilog, Yosys, OpenSTA, Cadence Xcelium and Genus<br>
**Software:** C, C++, Python, PyTorch, NumPy, scikit-learn, OpenMP, Linux
