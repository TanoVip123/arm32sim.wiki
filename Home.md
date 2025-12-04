Welcome to the arm32sim wiki!
Here is a list of supported instructions.
# ARM32 Simulator

This project is an **ARM32 Simulator**. It takes your ARM32 assembly code, assembles it, and executes it inside a fully controlled simulation environment.

At a high level, the simulator includes:

- A fully **4GB addressable memory**
- An **ALU** for data-processing operations
- An **Assembler**
- A **Simulator**
- User interfaces for editing, loading, and debugging programs

**Note:**  
This simulator does **not** support interrupts (SWI).  
This means:
- No breakpoints  
- No user input  
- No printing/output  
The console only shows simulator state changes and errors.

---

# Condition Flags

ARM32 supports conditional execution of nearly all instructions.  
The table below lists all condition codes and their meaning:

| Cond | Mnemonic | Meaning | Condition flags |
|------|----------|---------|-----------------|
| 0000 | EQ | Equal | Z == 1 |
| 0001 | NE | Not equal | Z == 0 |
| 0010 | CS | Carry set | C == 1 |
| 0011 | CC | Carry clear | C == 0 |
| 0100 | MI | Minus, negative | N == 1 |
| 0101 | PL | Plus, positive or zero | N == 0 |
| 0110 | VS | Overflow | V == 1 |
| 0111 | VC | No overflow | V == 0 |
| 1000 | HI | Unsigned higher | C == 1 and Z == 0 |
| 1001 | LS | Unsigned lower or same | C == 0 or Z == 1 |
| 1010 | GE | Signed greater than or equal | N == V |
| 1011 | LT | Signed less than | N != V |
| 1100 | GT | Signed greater than | Z == 0 and N == V |
| 1101 | LE | Signed less than or equal | Z == 1 or N != V |
| 1110 | AL | Always (unconditional) | Any |

---

# Supported Instructions

The simulator supports a broad subset of ARM32 instructions.  
`{S}` = updates flags  
`<c>` = condition code  
ARM32 supports conditional execution, meaning flags are checked before executing an instruction.

---

## Data Processing Register (Shift Immediate)

| Name | Syntax | Example |
|------|--------|---------|
| AND | AND{S}<c> <Rd>, <Rn>, <Rm>{, <shift>} | ANDSEQ R1, R2, R3, LSL #1 |
| EOR | EOR{S}<c> <Rd>, <Rn>, <Rm>{, <shift>} | EOREQ R1, R2, R3, LSL #1 |
| SUB | SUB{S}<c> <Rd>, <Rn>, <Rm>{, <shift>} | SUBSEQ R1, R2, R3, LSL #1 |
| RSB | RSB{S}<c> <Rd>, <Rn>, <Rm>{, <shift>} | RSBSEQ R1, R2, R3, LSL #1 |
| ADD | ADD{S}<c> <Rd>, <Rn>, <Rm>{, <shift>} | ADDSEQ R1, R2, R3, LSL #1 |
| ADC | ADC{S}<c> <Rd>, <Rn>, <Rm>{, <shift>} | ADCSEQ R1, R2, R3, LSL #1 |
| SBC | SBC{S}<c> <Rd>, <Rn>, <Rm>{, <shift>} | SBCSEQ R1, R2, R3, LSL #1 |
| RSC | RSC{S}<c> <Rd>, <Rn>, <Rm>{, <shift>} | RSCSEQ R1, R2, R3, LSL #1 |
| TST | TST<c> <Rn>, <Rm>{, <shift>} | TSTEQ R2, R3, LSL #1 |
| TEQ | TEQ<c> <Rn>, <Rm>{, <shift>} | TEQEQ R2, R3, LSL #1 |
| CMP | CMP<c> <Rn>, <Rm>{, <shift>} | CMPEQ R2, R3, LSL #1 |
| CMN | CMN<c> <Rn>, <Rm>{, <shift>} | CMNEQ R2, R3, LSL #1 |
| ORR | ORR{S}<c> <Rd>, <Rn>, <Rm>{, <shift>} | ORRSEQ R1, R2, R3, LSL #1 |
| MOV | MOV{S}<c> <Rd> <Rm> | MOVSEQ R1, R2 |
| LSL | LSL{S}<c> <Rd>, <Rm>, #<imm5> | LSLSEQ R2, R3, #1 |
| LSR | LSR{S}<c> <Rd>, <Rm>, #<imm5> | LSRSEQ R2, R3, #1 |
| ASR | ASR{S}<c> <Rd>, <Rm>, #<imm5> | ASRSEQ R2, R3, #1 |
| RRX | RRX{S}<c> <Rd>, <Rm> | RRXSEQ R1, R2 |
| ROR | ROR{S}<c> <Rd>, <Rm>, #<imm5> | RORSEQ R1, R3, #1 |
| BIC | BIC{S}<c> <Rd>, <Rn>, <Rm>{, <shift>} | BICSEQ R1, R2, R3, LSL #1 |
| MVN | MVN{S}<c> <Rd>, <Rm>{, <shift>} | MVNSEQ R2, R3, LSL #1 |

---

## Data Processing Register (Shift Register)

| Name | Syntax | Example |
|------|--------|---------|
| AND | AND{S}<c> <Rd>, <Rn>, <Rm>, <type> <Rs> | ANDSEQ R1, R2, R3, LSL R4 |
| EOR | EOR{S}<c> <Rd>, <Rn>, <Rm>, <type> <Rs> | EOREQ R1, R2, R3, LSL R4 |
| SUB | SUB{S}<c> <Rd>, <Rn>, <Rm>, <type> <Rs> | SUBSEQ R1, R2, R3, LSL R4 |
| RSB | RSB{S}<c> <Rd>, <Rn>, <Rm>, <type> <Rs> | RSBSEQ R1, R2, R3, LSL R4 |
| ADD | ADD{S}<c> <Rd>, <Rn>, <Rm>, <type> <Rs> | ADDSEQ R1, R2, R3, LSL R4 |
| ADC | ADC{S}<c> <Rd>, <Rn>, <Rm>, <type> <Rs> | ADCSEQ R1, R2, R3, LSL R4 |
| SBC | SBC{S}<c> <Rd>, <Rn>, <Rm>, <type> <Rs> | SBCSEQ R1, R2, R3, LSL R4 |
| RSC | RSC{S}<c> <Rd>, <Rn>, <Rm>, <type> <Rs> | RSCSEQ R1, R2, R3, LSL R4 |
| TST | TST<c> <Rn>, <Rm>, <type> <Rs> | TSTEQ R2, R3, LSL R4 |
| TEQ | TEQ<c> <Rn>, <Rm>, <type> <Rs> | TEQEQ R2, R3, LSL R4 |
| CMP | CMP<c> <Rn>, <Rm>, <type> <Rs> | CMPEQ R2, R3, LSL R4 |
| CMN | CMN<c> <Rn>, <Rm>, <type> <Rs> | CMNEQ R2, R3, LSL R4 |
| ORR | ORR{S}<c> <Rd>, <Rn>, <Rm>, <type> <Rs> | ORRSEQ R1, R2, R3, LSL R4 |
| LSL | LSL{S}<c> <Rd>, <Rn>, <Rm> | LSLSEQ R2, R3, R4 |
| LSR | LSR{S}<c> <Rd>, <Rm>, <Rm> | LSRSEQ R2, R3, R4 |
| ASR | ASR{S}<c> <Rd>, <Rm>, <Rm> | ASRSEQ R2, R3, R4 |
| ROR | ROR{S}<c> <Rd>, <Rm>, <Rm> | RORSEQ R1, R3, R4 |
| BIC | BIC{S}<c> <Rd>, <Rn>, <Rm>, <type> <Rs> | BICSEQ R1, R2, R3, LSL R4 |
| MVN | MVN{S}<c> <Rd>, <Rm>, <type> <Rs> | MVNSEQ R2, R3, LSL R4 |

---

## Data Processing Immediate

| Name | Syntax | Example |
|------|--------|---------|
| AND | AND{S}<c> <Rd>, <Rn>, #<const> | ANDSEQ R1, R2, #8 |
| EOR | EOR{S}<c> <Rd>, <Rn>, #<const> | EOREQ R1, R2, #8 |
| SUB | SUB{S}<c> <Rd>, <Rn>, #<const> | SUBSEQ R1, R2, #8 |
| RSB | RSB{S}<c> <Rd>, <Rn>, #<const> | RSBSEQ R1, R2, #8 |
| ADD | ADD{S}<c> <Rd>, <Rn>, #<const> | ADDSEQ R1, R2, #8 |
| ADC | ADC{S}<c> <Rd>, <Rn>, #<const> | ADCSEQ R1, R2, #8 |
| SBC | SBC{S}<c> <Rd>, <Rn>, #<const> | SBCSEQ R1, R2, #8 |
| RSC | RSC{S}<c> <Rd>, <Rn>, #<const> | RSCSEQ R1, R2, #8 |
| TST | TST<c> <Rn>, #<const> | TSTEQ R2, #8 |
| TEQ | TEQ<c> <Rn>, #<const> | TEQEQ R2, #8 |
| CMP | CMP<c> <Rn>, #<const> | CMPEQ R2, #8 |
| CMN | CMN<c> <Rn>, #<const> | CMNSEQ R2, #8 |
| ORR | ORR{S}<c> <Rd>, #<const> | ORRSEQ R1, #8 |
| MOV | MOV{S}<c> <Rd>, #<const> | MOVSEQ R2, #8 |
| BIC | BIC{S}<c> <Rd>, <Rn>, #<const> | BICSEQ R1, R2, #8 |
| MVN | MVN{S}<c> <Rd>, #<const> | MVNSEQ R2, #8 |

---

## Multiply and Multiply-Accumulate

| Name | Syntax | Example |
|------|--------|---------|
| MUL | MUL{S}<c> <Rd>, <Rn>, <Rm> | MULSEQ R1, R2, R3 |
| MLA | MLA{S}<c> <Rd>, <Rn>, <Rm>, <Ra> | MLASEQ R1, R2, R3, R4 |
| UMAAL | UMAAL<c> <RdLo>, <RdHi>, <Rn>, <Rm> | UMAALEQ R1, R2, R3, R4 |
| MLS | MLS<c> <Rd>, <Rn>, <Rm>, <Ra> | MLSEQ R1, R2, R3, R4 |
| UMULL | UMULL{S}<c> <RdLo>, <RdHi>, <Rn>, <Rm> | UMULLSEQ R1, R2, R3, R4 |
| UMLAL | UMLAL{S}<c> <RdLo>, <RdHi>, <Rn>, <Rm> | UMLALSEQ R1, R2, R3, R4 |
| SMULL | SMULL{S}<c> <RdLo>, <RdHi>, <Rn>, <Rm> | SMULLSEQ R1, R2, R3, R4 |
| SMLAL | SMLAL{S}<c> <RdLo>, <RdHi>, <Rn>, <Rm> | SMLALSEQ R1, R2, R3, R4 |

---

## Block Data Transfer

| Name | Syntax | Example |
|------|--------|---------|
| STMDA | STMDA<c> <Rn>{!}, <registers> | STMDAEQ R1!, {R2, R3} |
| STM / STMIA | STM/STMIA<c> <Rn>{!}, <registers> | STMEQ R1!, {R2, R3} |
| STMDB | STMDB<c> <Rn>{!}, <registers> | STMDBEQ R1!, {R2, R3} |
| STMIB | STMIB<c> <Rn>{!}, <registers> | STMIBEQ R1!, {R2, R3} |
| LDMDA | LDMDA<c> <Rn>{!}, <registers> | LDMDAEQ R1!, {R2, R3} |
| LDM / LDMIA | LDM/LDMIA<c> <Rn>{!}, <registers> | LDMEQ R1!, {R2, R3} |
| LDMDB | LDMDB<c> <Rn>{!}, <registers> | LDMDBEQ R1!, {R2, R3} |
| LDMIB | LDMIB<c> <Rn>{!}, <registers> | LDMIBEQ R1!, {R2, R3} |
| POP | POP<c> <registers> | POPEQ {R2, R3} |
| PUSH | PUSH<c> <registers> | PUSHEQ {R2, R3} |

---

## Load / Store

(STRB / LDRB use bytes instead of words.)

| Name | Syntax | Example |
|------|--------|---------|
| STR | STR<c> <Rt>, [<Rn>{, #+/-<imm12>}] | STREQ R1, [R0, #10] |
| STR | STR<c> <Rt>, [<Rn>], #+/-<imm12> | STREQ R1, [R0], #10 |
| STR | STR<c> <Rt>, [<Rn>, #+/-<imm12>]! | STREQ R1, [R0, #10]! |
| STR | STR<c> <Rt>, [<Rn>, <Rm>{, <shift>}] | STREQ R1, [R0, R2, LSL #10] |
| STR | STR<c> <Rt>, [<Rn>, <Rm>{, <shift>}]! | STREQ R1, [R0, R2, ASR #10]! |
| STR | STR<c> <Rt>, [<Rn>], <Rm>{, <shift>} | STREQ R1, [R0], R2, ROR #10 |
| LDR | LDR<c> <Rt>, [<Rn>{, #+/-<imm12>}] | LDREQ R1, [R0, #10] |
| LDR | LDR<c> <Rt>, [<Rn>], #+/-<imm12> | LDREQ R1, [R0], #10 |
| LDR | LDR<c> <Rt>, [<Rn>, #+/-<imm12>]! | LDREQ R1, [R0, #10]! |
| LDR | LDR<c> <Rt>, [<Rn>, <Rm>{, <shift>}] | LDREQ R1, [R0, R2, LSL #10] |
| LDR | LDR<c> <Rt>, [<Rn>, <Rm>{, <shift>}]! | LDREQ R1, [R0, R2, ASR #10]! |
| LDR | LDR<c> <Rt>, [<Rn>], <Rm>{, <shift>} | LDREQ R1, [R0], R2, ROR #10 |
| LDR | LDR<c> <Rt>, <label> | LDREQ R0, label |

---

## Branch Instructions

| Name | Syntax | Example |
|------|--------|---------|
| B | B<c> <label> | BEQ label |
| BL | BL<c> <label> | BLEQ label |
| BX | BX<c> <Rm> | BX R0 |
| BLX | BLX<c> <Rm> | BLX R0 |

---

## Swap

(Use `SWPB` for byte access.)

| Name | Syntax | Example |
|------|--------|---------|
| SWP | SWP{B}<c> <Rt>, <Rt2>, [<Rn>] | SWP R1, R2, [R3] |

---

## Other Instructions

| Name | Syntax | Example |
|------|--------|---------|
| MOVW | MOVW<c> <Rt>, #<imm16> | MOVW R1, #123 |
| MOVT | MOVT<c> <Rt>, #<imm16> | MOVT R1, #123 |

---
