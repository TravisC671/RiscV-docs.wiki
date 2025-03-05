# From page 107
pr's welcome

<details>
<summary> <b>adc</b> - Add with Carry</summary>

***

<b>p. 86</b>

### syntax
`adc{s} Rd, Rn, Rm`<br>
<b>{s}</b> determines if the operation affects the pstate <br>
<b>Rd</b> is the destination register where the sum is stored<br> 
<b>Rn, Rm</b> are the registers to be added together,

### details
This operation adds the carry bit from the PSTATE <br>
Rd <- Rn + Rm + carry

***

</details>

<details>
<summary> <b>add</b> - Add</summary>

***

<b>p. 86</b>

### syntax
`add{s} Rd, Rn, <Operand 2>`<br>
<b>{s}</b> determines if the operation affects the pstate <br>
<b>Rd</b> is the destination register where the sum is stored<br> 
<b>Rn </b> is the register to be added to,
<b><Operand 2><b> tbd

### details
This operation adds two registers together, with some extra options<br>
Rd <- Rn + Rx

***

</details>

<details>
<summary> <b>adr</b> - Form PC-Relative Address</summary>

***

<b>p. 78</b>

### syntax
`adr Rd, <label>`<br>
<b>Rd</b> is the destination register where the 64bit address will be stored<br> 
<b><label></b> is the label where the address is stored,

### details
This instruction is more efficient than `ldr Rx, = Label` because it can calculate the 64 bit address in one or two instructions without performin memory access. Has a range of +- 1 MB (adrp has a range of +- 4 GB)<br>
Rd <- address of label

***

</details>