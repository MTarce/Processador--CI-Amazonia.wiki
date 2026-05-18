Ideia:

> Implementar: Shifts, Comparações e mais branches.

# Implementando SHIFTS

A ideia é implementar: 

| Instrução  | Função                 |
|------------|-------------------------|
| SLL        | shift left              |
| SRL        | shift right lógico      |
| SRA        | shift right aritmético  |


Um exemplo SLL:

> SLL x3, x1, x2

Ou seja, x3 = x1 << x2

----

## Ajustando `alu.sv`

```c
module alu (
    input  logic [31:0] a,
    input  logic [31:0] b,
    input  logic [2:0]  alu_op,
    output logic [31:0] result,
    output logic zero
);

always_comb begin

   case (alu_op)

	    3'b000: result = a + b; // ADD
	    3'b001: result = a - b; // SUB

	    3'b010: result = a & b; // AND
	    3'b011: result = a | b; // OR
	    3'b100: result = a ^ b; // XOR

	    3'b101: result = a << b[4:0]; // SLL

	    3'b110: result = a >> b[4:0]; // SRL

	    3'b111: result = $signed(a) >>> b[4:0]; // SRA

	    default: result = 32'd0;

    endcase
end

assign zero = (result == 0);

endmodule
```
## Ajuste no `control_unit.sv`

adicionar : 

```c
   {7'b0000000, 3'b001}: alu_op = 3'b101; // SLL

   7'b0000000, 3'b101}: alu_op = 3'b110; // SRL

   {7'b0100000, 3'b101}: alu_op = 3'b111; // SRA
```
## Ajuste em `instr_men.sv`

Adicionar antes do JAL: 

```c
// SLL x10, x1, x2
mem[13] = 32'h00209533;

// SRL x11, x1, x2
mem[14] = 32'h0020D5B3;

// SRA x12, x1, x2
mem[15] = 32'h4020D633;
```
Como x1 e x2 = 10. 

Teremos:

SLL --> `10 << 10 = 10240`

SRL --> `10 >> 10 = 0`

## Resultado: 

<img src="https://github.com/user-attachments/assets/96340c63-eac8-41a3-9825-5452d367398a">

Observações: 

> Alu_op:

101 --> SLL

101 --> SRL

111 --> SRA

> alu_out: 

SLL --> 10240

SRL e SRA --> 0


# Implementar SLT + BNE

| Instrução | Função              |
|------------|----------------------|
| SLT        | set less than        |
| BNE        | branch if not equal  |

Ideia: 

> SLT x13, x1, x2

Ou seja: 

```c
se x1 < x2:
    x13 = 1
senão:
    x13 = 0
```

## Atualizar a `alu.sv`

> Operação SLT : 3'b1000

```c
module alu (
    input  logic [31:0] a,
    input  logic [31:0] b,
    input  logic [3:0]  alu_op,
    output logic [31:0] result,
    output logic zero
);

always_comb begin

   case (alu_op)

	    3'b000: result = a + b; // ADD
	    3'b001: result = a - b; // SUB

	    3'b010: result = a & b; // AND
	    3'b011: result = a | b; // OR
	    3'b100: result = a ^ b; // XOR

	    3'b101: result = a << b[4:0]; // SLL

	    3'b110: result = a >> b[4:0]; // SRL

	    3'b111: result = $signed(a) >>> b[4:0]; // SRA
	   
    	    // SLT
    	    4'b1000:
        	result = ($signed(a) < $signed(b)) ? 32'd1 : 32'd0;

	    default: result = 32'd0;

    endcase
end

assign zero = (result == 0);

endmodule

```
> Atualizar todos os arquivos para `logic [3:0] alu_op`

## Atualizar control_unit.sv

adicionar em R-Type: 

`{7'b0000000, 3'b010}: alu_op = 4'b1000; // SLT`

## Ajuste na instr_mem.sv

adicionar:

```c
// SLT x13, x1, x2
mem[16] = 32'h0020A6B3;
```

## Resultado: 

<img src="https://github.com/user-attachments/assets/3fe6ed54-2b6f-485d-a9aa-353e2da3e97e">
