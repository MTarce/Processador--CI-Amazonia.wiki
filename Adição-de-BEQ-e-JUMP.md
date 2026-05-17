# Implementando o BEQ

`BEQ x1, x2, +8` --> se x1 == x2 pula 8 bytes

O que foi preciso adicionar: 

* branch --> habilita branch
* zero flab --> detectar igualdade
* branch target --> calcular salto
* PC mux --> escolher proximo PC

## Ajustar a `alu.sv`

+ `output logic zero`

+ `assign zero = (result == 0);`

```c
module alu (

    input  logic [31:0] a,
    input  logic [31:0] b,

    input  logic [2:0] alu_op,

    output logic [31:0] result,
    output logic zero
);

always_comb begin

    case (alu_op)

        3'b000: result = a + b;
        3'b001: result = a - b;
        3'b010: result = a & b;
        3'b011: result = a | b;
        3'b100: result = a ^ b;

        default: result = 32'd0;

    endcase
end

assign zero = (result == 0);

endmodule
```
## Ajustar a `control_unit.sv`
`output logic branch,`
`branch = 0;`
`assign imm = {{20{instr[31]}}, instr[31:20]};`

````c
7'b1100011: begin

    branch    = 1;

    reg_write = 0;

    alu_src   = 0;

    alu_op    = 3'b001; // SUB

end

````


```c
module control_unit (

    input  logic [31:0] instr,

    output logic [4:0] rs1,
    output logic [4:0] rs2,
    output logic [4:0] rd,

    output logic [31:0] imm,

    output logic reg_write,
    output logic alu_src,

    output logic [2:0] alu_op,

    output logic mem_write,
    output logic mem_read,
    output logic mem_to_reg,

    output logic branch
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

always_comb begin

    case (opcode)

        // ==========================================
        // B-TYPE (BEQ)
        // ==========================================

        7'b1100011: begin

            imm = {

                {19{instr[31]}},

                instr[31],
                instr[7],

                instr[30:25],

                instr[11:8],

                1'b0
            };

        end

        // ==========================================
        // Default (I-type)
        // ==========================================

        default: begin

            imm = {{20{instr[31]}}, instr[31:20]};

        end
    endcase
end

// =====================
// Controle principal
// =====================

always_comb begin

    // =====================
    // Defaults
    // =====================

    reg_write = 0;

    alu_src   = 0;

    alu_op    = 3'b000;

    mem_write = 0;
    mem_read  = 0;

    mem_to_reg = 0;

    branch = 0;

    case (opcode)

        // ==================================================
        // I-TYPE
        // ==================================================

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

        // ==================================================
        // R-TYPE
        // ==================================================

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

        // ==================================================
        // LOAD (LW)
        // ==================================================

        7'b0000011: begin

            reg_write = 1;

            alu_src   = 1;

            mem_read  = 1;

            mem_to_reg = 1;

            alu_op = 3'b000;

        end

        // ==================================================
        // STORE (SW)
        // ==================================================

        7'b0100011: begin

            reg_write = 0;

            alu_src   = 1;

            mem_write = 1;

            alu_op = 3'b000;

        end

        // ==================================================
        // BRANCH (BEQ)
        // ==================================================

        7'b1100011: begin

            branch    = 1;

            reg_write = 0;

            alu_src   = 0;

            alu_op    = 3'b001; // SUB

        end

        // ==================================================
        // DEFAULT
        // ==================================================

        default: begin

            reg_write = 0;

            alu_src   = 0;

            alu_op    = 3'b000;

            mem_write = 0;

            mem_read  = 0;

            mem_to_reg = 0;

            branch = 0;

        end
    endcase
end

endmodule
```

## Ajustar `datapath.sv`
`output logic zero`

`.zero(zero)`

```c
module datapath (

    input  logic clk,

    input  logic reg_write,
    input  logic alu_src,

    input  logic mem_write,
    input  logic mem_read,
    input  logic mem_to_reg,

    input  logic [2:0] alu_op,

    input  logic [4:0] rs1,
    input  logic [4:0] rs2,
    input  logic [4:0] rd,

    input  logic [31:0] imm,

    output logic [31:0] alu_out,
    output logic zero
);

// =====================
// Sinais internos
// =====================

logic [31:0] rd1;
logic [31:0] rd2;

logic [31:0] alu_b;

// memória
logic [31:0] mem_data;

// writeback
logic [31:0] writeback_data;

// =====================
// Register File
// =====================

regfile rf (

    .clk(clk),

    .we(reg_write),

    .rs1(rs1),
    .rs2(rs2),

    .rd(rd),

    // antes era alu_out
    .wd(writeback_data),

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

    .result(alu_out),
    .zero(zero)
);

// =====================
// Data Memory
// =====================

data_mem dmem (

    .clk(clk),

    .we(mem_write),

    .addr(alu_out),

    .wd(rd2),

    .rd(mem_data)
);

// =====================
// Writeback MUX
// =====================

assign writeback_data =
    (mem_to_reg) ? mem_data : alu_out;

endmodule
```

## Ajuste na `instr_mem.sv`

```c
module instr_mem (

    input  logic [31:0] addr,
    output logic [31:0] instr
);

logic [31:0] mem [0:255];

initial begin

    // ADDI x1, x0, 10
    mem[0] = 32'h00A00093;

    // ADDI x2, x0, 10
    mem[1] = 32'h00A00113;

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
    
    // SW x1, 0(x0)
    mem[7] = 32'h00102023;

    // LW x8, 0(x0)
    mem[8] = 32'h00002403;
    
    // BEQ x1, x2, +8
    mem[9] = 32'h00208863;
    
    //mem[9] = 32'h00208463;

end

assign instr = mem[addr[9:2]];

endmodule

```

## Resultado:

<img src="https://github.com/user-attachments/assets/4da9800b-6e79-4676-8efa-a58d9a2c0452">


# Implementando o JUMP

## Adicionar no `control_unit.sv`

`output logic jump,`

Criar immeditate J-Type
```c
7'b1101111: begin

    imm = {

        {11{instr[31]}},

        instr[31],

        instr[19:12],

        instr[20],

        instr[30:21],

        1'b0
    };

end
```
Adicionar opcode JAL

```c
7'b1101111: begin

    jump = 1;

    reg_write = 1;

    alu_src = 0;

    alu_op = 3'b000;

end
```
Em always_comb begin

`jump = 0;`

## Ajustar o `top.sv`

Adicionar `logic jump;`
`logic [31:0] pc_plus4;`
`assign pc_plus4 = pc + 4;`

Instanciar no control unit:

`.jump(jump),`

Atualizar o mux do PC:

```c
assign next_pc =

    (jump)
    ? branch_target

    : (branch && zero)
        ? branch_target

        : (pc + 4);
```
adicionar em datapath em `top.sv`

`.jump(jump),`
`.pc_plus4(pc_plus4),`

## Ajustar o `datapath.sv`

Adicionar entradas: 

`input logic jump,`
`input logic [31:0] pc_plus4,`

Modificar o writeback mux:

```c
assign writeback_data =

    (jump)
    ? pc_plus4

    : (mem_to_reg)
        ? mem_data

        : alu_out;
```

## Ajuste no `instr_mem.sv`

Código mais organizado e melhorado para visualizar a
implementação do jump.

```c
module instr_mem (

    input  logic [31:0] addr,
    output logic [31:0] instr
);

logic [31:0] mem [0:255];

initial begin

    // ==========================================
    // ADDI
    // ==========================================

    // ADDI x1, x0, 10
    mem[0] = 32'h00A00093;

    // ADDI x2, x0, 10
    mem[1] = 32'h00A00113;

    // ==========================================
    // R-TYPE
    // ==========================================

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

    // ==========================================
    // STORE / LOAD
    // ==========================================

    // SW x1, 0(x0)
    mem[7] = 32'h00102023;

    // LW x8, 0(x0)
    mem[8] = 32'h00002403;

    // ==========================================
    // JUMP
    // ==========================================

    // JAL x9, +8
    mem[9] = 32'h008004EF;

    // instrução que deve ser pulada
    mem[10] = 32'h00100493;

    // destino do jump
    mem[11] = 32'h00200513;

    // ==========================================
    // BRANCH
    // ==========================================

    // BEQ x1, x2, +16
    mem[12] = 32'h00208863;

end

assign instr = mem[addr[9:2]];

endmodule

```

## Resultado: 

<img src="https://github.com/user-attachments/assets/64700616-033c-4a47-9cfd-81f6c2566428">

Observações do resultado: 

> Jump = 1 acionado no time de 90s.
Ou seja, a unidade de controle detectou opcode 1101111

> O PC deu salto em 44 --> 64, o que implica o `next_pc = branch_target`

> dr = 9, como esperado pois foi escrito na instrução x9.

> pc_plus4 correto pois 40--44--48 indicando a lógica de retorno funcional. Na instrução JAL x9, offset que significa x9 = pc + 4 que implica x9 = 48. 

Lembrando os sinais: 

`pc---> endereço atual`

`pc_plus4 --> proximo endereço sequencial`

`next_pc --> endereço realmente escolhido`

`branch_target --> alvo do salto`
