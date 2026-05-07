# Welcome to the Processador---CI-Amazonia wiki!

## ETAPA 1 -  ESTRUTURA MÍNIMA DO CPU
###  📌 PC (Program Counter)
```c
module pc (
    input  logic clk,
    input  logic rst,
    input  logic [31:0] next_pc,
    output logic [31:0] pc_out
);

always_ff @(posedge clk or posedge rst) begin
    if (rst)
        pc_out <= 32'd0;
    else
        pc_out <= next_pc;
end

endmodule

```
### 📌 ALU
```c
module alu (
    input  logic [31:0] a,
    input  logic [31:0] b,
    input  logic [2:0]  alu_op,
    output logic [31:0] result
);

always_comb begin
    case (alu_op)
        3'b000: result = a + b; // ADD
        3'b001: result = a - b; // SUB
        3'b010: result = a & b; // AND
        3'b011: result = a | b; // OR
        default: result = 32'd0;
    endcase
end

endmodule

```
### 📌 Banco de registradores

```c
module regfile (
    input  logic clk,
    input  logic we, // write enable
    input  logic [4:0] rs1, rs2, rd,
    input  logic [31:0] wd, // write data
    output logic [31:0] rd1, rd2
);

logic [31:0] regs [31:0];

// leitura
assign rd1 = regs[rs1];
assign rd2 = regs[rs2];

// escrita
always_ff @(posedge clk) begin
    if (we && rd != 0)
        regs[rd] <= wd;
end

initial begin
    integer i;
    for (i = 0; i < 32; i++)
        regs[i] = 0;
end

endmodule
```
`wd`: write data

`rd`: Register destination --> registrador x1 ou x2

`we`: Write Enable --> 1 escreve e 0 não


### 📌 Testbench
```c
module tb;

logic clk = 0;
always #5 clk = ~clk;

// sinais
logic we;
logic [4:0] rs1, rs2, rd;
logic [31:0] wd, rd1, rd2;
logic [31:0] alu_out;

// dump para GTKWave
initial begin
    $dumpfile("wave.vcd");
    $dumpvars(0, tb);
end

// instâncias
regfile rf (.*);

alu alu0 (
    .a(rd1),
    .b(rd2),
    .alu_op(3'b000),
    .result(alu_out)
);

initial begin
    we  = 0;
    rs1 = 0;
    rs2 = 0;
    rd  = 0;
    wd  = 0;

    // escrever x1 = 10
    @(posedge clk);
    we = 1;
    rd = 5'd1;
    wd = 32'd10;

    @(posedge clk);
    we = 0;

    // escrever x2 = 5
    @(posedge clk);
    we = 1;
    rd = 5'd2;
    wd = 32'd5;

    @(posedge clk);
    we = 0;

    // ler
    rs1 = 5'd1;
    rs2 = 5'd2;
    #1;

    $display("Resultado: %d", alu_out);

    #20;
    $finish;
end

endmodule
```

### Resultado - Operação de SOMA 10 + 5 

<img src="https://github.com/user-attachments/assets/7e3767bc-5a86-4556-8384-16e7fcc53ce9">

## ETAPA 2 - Fazer a primeira instrução real (ADDI)
-----
O que implementar ? 
* ADDI x1, x0, 10 (assembly)
* x1 = x0 + 10 (tradução)

###  :repeat: PC (Program Counter), Alu e Banco de registradores iguais.

###  📌 Instrução de memória

```c

// imm
// rs1
// rd
// opcode

module instr_mem (
    input  logic [31:0] addr,
    output logic [31:0] instr
);

logic [31:0] mem [0:255];

initial begin
    mem[0] = 32'h00A00093; // ADDI x1, x0, 10
end

assign instr = mem[addr[9:2]];

endmodule
```
`ADDI x1, x0 , 10`

`X1`: Registrador destino

`x0`: Registrador orgiem (valor usado na soma)


###  📌 Unidade de controle
```c
module control_unit (
    input  logic [31:0] instr,
    output logic [4:0] rs1, rd,
    output logic [31:0] imm,
    output logic reg_write,
    output logic alu_src
);

assign rs1 = instr[19:15];
assign rd  = instr[11:7];
assign imm = {{20{instr[31]}}, instr[31:20]};

// ADDI opcode = 0010011
assign reg_write = (instr[6:0] == 7'b0010011);
assign alu_src   = 1'b1;

endmodule

```

###  📌 TOP - Conecta os módulos
```c

//TOP
// PC + instr_mem + control + datapath

module top (
    input logic clk,
    input logic rst
);

// =====================
// Sinais internos
// =====================

// PC
logic [31:0] pc;
logic [31:0] next_pc;

// Instruction
logic [31:0] instr;

// Controle
logic [4:0] rs1;
logic [4:0] rd;
logic [31:0] imm;

logic reg_write;
logic alu_src;

// Datapath
logic [31:0] alu_out;

// =====================
// PC
// =====================

assign next_pc = pc + 4;

pc pc0 (
    .clk(clk),
    .rst(rst),
    .next_pc(next_pc),
    .pc_out(pc)
);

// =====================
// Instruction Memory
// =====================

instr_mem imem (
    .addr(pc),
    .instr(instr)
);

// =====================
// Control Unit
// =====================

control_unit ctu (
    .instr(instr),
    .rs1(rs1),
    .rd(rd),
    .imm(imm),
    .reg_write(reg_write),
    .alu_src(alu_src)
);

// =====================
// Datapath
// =====================

datapath dp (
    .clk(clk),
    .reg_write(reg_write),
    .alu_src(alu_src),

    .rs1(rs1),
    .rd(rd),
    .imm(imm),

    .alu_out(alu_out)
);

endmodule

```

###  📌 Datapath
* Datapath = caminho dos dados
Inclui:
1. PC
2. Regfile
3. ALU
4. MUX

```c
module datapath (
    input  logic clk,
    input  logic reg_write,
    input  logic alu_src,

    input  logic [4:0] rs1, rd,
    input  logic [31:0] imm,

    output logic [31:0] alu_out
);

logic [31:0] rd1, rd2, alu_b;

regfile rf (
    .clk(clk),
    .we(reg_write),
    .rs1(rs1),
    .rs2(5'd0),
    .rd(rd),
    .wd(alu_out),
    .rd1(rd1),
    .rd2(rd2)
);

assign alu_b = (alu_src) ? imm : rd2;

alu alu0 (
    .a(rd1),
    .b(alu_b),
    .alu_op(3'b000),
    .result(alu_out)
);

endmodule

```

###  📌 Testbench

```c
module tb;

logic clk = 0;
logic rst = 1;

always #5 clk = ~clk;

top uut (
    .clk(clk),
    .rst(rst)
);

initial begin
    $dumpfile("wave.vcd");
    $dumpvars(0, tb);

    #10 rst = 0;

    #100;

    $finish;
end

endmodule
```

### Resultado - CPU executnado sozinho ADDI x1,x0,10
<img src="https://github.com/user-attachments/assets/1a7fe8c8-5f4a-4969-97cb-0652f515ee87">

### Erros:
1. Design inicial não alinhado no tempo. 

   a. todos os dados entram ao mesmo tempo.

1.1 - Dados precisam entrar em tempos diferentes no  systolic array

1.2 - Solução: Skew (atraso controlado)



## FLUXO

PC gera endereços : 0 --> 4 --> 8 --> 12 ..
Cada instrução do RISC-V ocupa 32 bits(4bytes)





