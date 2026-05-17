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

## Desenvolvendo um RISC-V RV32I monociclo funcional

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
        3'b100: result = a ^ b; // XOR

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

### 📌 Unidade de controle

```c
module control_unit (

    input  logic [31:0] instr,

    output logic [4:0] rs1,
    output logic [4:0] rs2,
    output logic [4:0] rd,

    output logic [31:0] imm,

    output logic reg_write,
    output logic alu_src,

    output logic [2:0] alu_op
);

// =====================
// Campos da instrução
// =====================

logic [6:0] opcode;
logic [2:0] funct3;
logic [6:0] funct7;

assign opcode = instr[6:0];
assign funct3 = instr[14:12];
assign funct7 = instr[31:25];

// =====================
// Registradores
// =====================

assign rs1 = instr[19:15];
assign rs2 = instr[24:20];
assign rd  = instr[11:7];

// =====================
// Immediate
// =====================

assign imm = {{20{instr[31]}}, instr[31:20]};

// =====================
// Controle principal
// =====================

always_comb begin

    // defaults
    reg_write = 0;
    alu_src   = 0;
    alu_op    = 3'b000;

    case (opcode)

        // =====================
        // I-TYPE (ADDI)
        // =====================

        7'b0010011: begin

            reg_write = 1;
            alu_src   = 1;

            case (funct3)

                3'b000: alu_op = 3'b000; // ADDI
                3'b111: alu_op = 3'b010; // ANDI
                3'b110: alu_op = 3'b011; // ORI
                3'b100: alu_op = 3'b100; // XORI

                default: alu_op = 3'b000;

            endcase
        end

        // =====================
        // R-TYPE
        // =====================

        7'b0110011: begin

            reg_write = 1;
            alu_src   = 0;

            case ({funct7, funct3})

                {7'b0000000, 3'b000}: alu_op = 3'b000; // ADD
                {7'b0100000, 3'b000}: alu_op = 3'b001; // SUB
                {7'b0000000, 3'b111}: alu_op = 3'b010; // AND
                {7'b0000000, 3'b110}: alu_op = 3'b011; // OR
                {7'b0000000, 3'b100}: alu_op = 3'b100; // XOR

                default: alu_op = 3'b000;

            endcase
        end

        default: begin

            reg_write = 0;
            alu_src   = 0;
            alu_op    = 3'b000;

        end
    endcase
end

endmodule

```
### 📌 Memória de instrução

```c
module instr_mem (

    input  logic [31:0] addr,
    output logic [31:0] instr
);

logic [31:0] mem [0:255];

initial begin

    // ADDI x1, x0, 10
    mem[0] = 32'h00A00093;

    // ADDI x2, x0, 5
    mem[1] = 32'h00500113;

    // ADD x3, x1, x2
    mem[2] = 32'h002081B3;

    // SUB x4, x1, x2
    mem[3] = 32'h40208233;

    // AND x5, x1, x2
    mem[4] = 32'h0020F2B3;

    // OR x6, x1, x2
    mem[5] = 32'h0020E333;

    // XOR x7, x1, x2
    mem[6] = 32'h0020C3B3;

end

assign instr = mem[addr[9:2]];

endmodule

```

### 📌 Datapath

```c
module datapath (

    input  logic clk,

    input  logic reg_write,
    input  logic alu_src,

    input  logic [2:0] alu_op,

    input  logic [4:0] rs1,
    input  logic [4:0] rs2,
    input  logic [4:0] rd,

    input  logic [31:0] imm,

    output logic [31:0] alu_out
);

logic [31:0] rd1;
logic [31:0] rd2;

logic [31:0] alu_b;

// =====================
// Register File
// =====================

regfile rf (

    .clk(clk),
    .we(reg_write),

    .rs1(rs1),
    .rs2(rs2),

    .rd(rd),

    .wd(alu_out),

    .rd1(rd1),
    .rd2(rd2)
);

// =====================
// MUX da ALU
// =====================

assign alu_b = (alu_src) ? imm : rd2;

// =====================
// ALU
// =====================

alu alu0 (

    .a(rd1),
    .b(alu_b),

    .alu_op(alu_op),

    .result(alu_out)
);

endmodule


```

### 📌 TOP

```c
module top (

    input logic clk,
    input logic rst
);

// =====================
// PC
// =====================

logic [31:0] pc;
logic [31:0] next_pc;

// =====================
// Instruction
// =====================

logic [31:0] instr;

// =====================
// Controle
// =====================

logic [4:0] rs1;
logic [4:0] rs2;
logic [4:0] rd;

logic [31:0] imm;

logic reg_write;
logic alu_src;

logic [2:0] alu_op;

// =====================
// Datapath
// =====================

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

control_unit cu (

    .instr(instr),

    .rs1(rs1),
    .rs2(rs2),
    .rd(rd),

    .imm(imm),

    .reg_write(reg_write),
    .alu_src(alu_src),

    .alu_op(alu_op)
);

// =====================
// Datapath
// =====================

datapath dp (

    .clk(clk),

    .reg_write(reg_write),
    .alu_src(alu_src),

    .alu_op(alu_op),

    .rs1(rs1),
    .rs2(rs2),
    .rd(rd),

    .imm(imm),

    .alu_out(alu_out)
);

endmodule

```
### 📌 TestBench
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

    #10;
    rst = 0;

    #200;

    $finish;
end

endmodule

```

### Resultado:

<img src="https://github.com/user-attachments/assets/921b4ad7-01a3-4d11-940e-99171f43fc12">

# Implementando SW e LW:

`SW`: Store load
`LW`: Load Word

**Salvar dados:**

`SW x1, 0(x0)` --> salva x1 na memória

**Carregar dados:** 

`LW x8, 0(x0)` --> Lê memoria e coloca em x8

Agots temos o fluxo  `ALU --> memoria --> registrador`

## Criação do `data_men.sv`

```c
module data_mem (

    input  logic clk,

    input  logic we,

    input  logic [31:0] addr,
    input  logic [31:0] wd,

    output logic [31:0] rd
);

logic [31:0] mem [0:255];

// leitura
assign rd = mem[addr[9:2]];

// escrita
always_ff @(posedge clk) begin

    if (we)
        mem[addr[9:2]] <= wd;

end

endmodule
```
### Adicionar em `control_unit.sv`

`output logic mem_write,`
`output logic mem_read,`
`output logic mem_to_reg,`

```c

//LOAD
7'b0000011: begin

    reg_write = 1;

    alu_src   = 1;

    mem_read  = 1;

    mem_to_reg = 1;

    alu_op = 3'b000;

end

// STORE
7'b0100011: begin

    reg_write = 0;

    alu_src   = 1;

    mem_write = 1;

    alu_op = 3'b000;

end

```
### Adicionar em `datapath.sv`

```c

logic [31:0] mem_data;
logic [31:0] writeback_data;

assign writeback_data =
    (mem_to_reg) ? mem_data : alu_out;

----------------------------------------

data_mem dmem (

    .clk(clk),

    .we(mem_write),

    .addr(alu_out),

    .wd(rd2),

    .rd(mem_data)
);
```

### Adicionar em `instr_mem.sv`

```c
// SW x1, 0(x0)
mem[7] = 32'h00102023;

// LW x8, 0(x0)
mem[8] = 32'h00002403;
```

### Ajustando o testbench:

```c
module tb;

logic clk = 0;
logic rst = 1;

// =====================
// Clock
// =====================

always #5 clk = ~clk;

// =====================
// CPU
// =====================

top uut (
    .clk(clk),
    .rst(rst)
);

// =====================
// GTKWave
// =====================

initial begin

    $dumpfile("wave.vcd");
    $dumpvars(0, tb);

end

// =====================
// Teste
// =====================

initial begin

    // reset
    #10;
    rst = 0;

    // tempo suficiente
    #400;

    $finish;

end

endmodule
```

## Resultado: 

<img src="https://github.com/user-attachments/assets/22c387c4-034a-4152-a607-24496c179c2b">


Até aqui foi implementado:

1. FETCH
2. DECODE
3. EXECUTE
4. MEMORY
5. WRITEBACK

## FLUXO

PC gera endereços : 0 --> 4 --> 8 --> 12 ..
Cada instrução do RISC-V ocupa 32 bits(4bytes)





