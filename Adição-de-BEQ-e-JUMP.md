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