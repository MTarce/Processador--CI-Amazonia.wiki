# Projeto: Mini processador RISC-V RV32I monociclo em SystemVerilog
# Processador

O Processador é um grande circuito lógico composto por vários módulos. Sendo capaz de seguir um conjunto de instruções e realizar operações lógicas e aritméticas.

# Ideia do projeto

*Desenvolver um processador baseado na arquitetura RISC-V

`RISC-V`: Reduced Instruction Set Computer (Conjunto de instruções reduzido)

## Estrutura de uma instrução RISC-V

| funct7 | rs2 | rs1 | funct3 | rd | opcode |

31      25 24 20 19 15 14   12 11 7 6      0

| funct7 | rs2 | rs1 | funct3 | rd | opcode |

`opcode`: define a CATEGORIA da operação

`rd`: registrador destino

`rs1, rs2`: registradores fonte

`funct3, funct7`: refinam a operação

O RISC-V é uma arquitetura de instruções (ISA)

## ARQUITETURA MODULAR RTL

Arquivos:
 
`pc.sv            |  Program Counter`

`instr_mem.sv     | Memória de instruções`

`Control_unit.sv  | Unidade de controle`

`datapath.sv      | Caminho de dados`

`alu.sv           | Unidade lógica e aritmétrica`

`regfile.sv       | Banco de registradores`

`data_men.sv      | Memória de dados`

`top.sv           | Integração geral`

`tb_risc-v.sv     | Testbench`

## ISA RISC-V RV32I

## Instruções implementadas

| Tipo       | Instrução | Status |
|------------|------------|--------|
| Immediate  | ADDI       | ✔ |
| Arithmetic | ADD        | ✔ |
| Arithmetic | SUB        | ✔ |
| Logic      | AND        | ✔ |
| Logic      | OR         | ✔ |
| Logic      | XOR        | ✔ |
| Memory     | LW         | ✔ |
| Memory     | SW         | ✔ |
| Branch     | BEQ        | ✔ |
| Jump       | JAL        | ✔ |
| Shift      | SLL        | ✔ |
| Shift      | SRL        | ✔ |
| Shift      | SRA        | ✔ |
| Comparation      | SLT        | ✔ |
