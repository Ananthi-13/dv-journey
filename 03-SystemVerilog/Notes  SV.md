20-12-2026 
# SystemVerilog Notes

> It adds powerful features for design verification: easier to create test benches, write assertions, randomize test cases, and build reusable verification environments.

---

## Data Types

`logic`, `bit`, `byte`, `shortint`, `longint`, `int`, `integer`, `time`

- **`logic`**: Replaces uses of `reg`, easier to use than `reg`.
  ```systemverilog
  logic a;
  ```
- **`bit`**: A two-state datatype (e.g., `0` or `1`).
  - Faster than 4-state types.
- **`byte`**: An 8-bit signed datatype (`-128` to `127`).
- **`shortint`**: A 16-bit signed integer (`-32768` to `32767`).
- **`int`**: A 32-bit signed integer. Used for loop variables, counters, and calculations in verification.
- **`longint`**: 64-bit signed integer.
- **`integer`**: 32-bit signed datatype, but in SystemVerilog `int` is preferred.
- **`time`**: Stores simulation time as a 64-bit value.

### Format Specifiers

| Specifier | Meaning |
| :--- | :--- |
| `%b` | Binary |
| `%o` | Octal |
| `%d` | Decimal |
| `%h` or `%x` | Hexadecimal |
| `%c` | Character (ASCII) |
| `%s` | String |
| `%f` | Real number |
| `%t` | Simulation time |

### Summary About Data Types

| Data Type | Signedness | States | Bit Width |
| :--- | :--- | :--- | :--- |
| `logic` | Unsigned | — | — |
| `bit` | Unsigned | — | — |
| `time` | Unsigned | — | 64-bit |
| `byte` | Signed | 2-state | 8-bit |
| `shortint` | Signed | 2-state | 16-bit |
| `int` | Signed | 2-state | 32-bit |
| `longint` | Signed | 2-state | 64-bit |
| `integer` | Signed | 4-state | 32-bit |

- **Signed**: `+`, `-`, `0`
- **Unsigned**: `0` or `+`
- **Bit widths**:
  - `8 bit` — `byte`
  - `16 bit` — `shortint`
  - `32 bit` — `int`, `integer`
  - `64 bit` — `longint`

---

## Arrays

Used to store multiple values of the same data type:

```systemverilog
logic arr[a];
```

### Types of Arrays

- **Packed array**: Stores bits next to each other.
  ```systemverilog
  logic [0:7] data;
  ```

- **Unpacked array**: Stores multiple separate elements.
  ```systemverilog
  logic data[8];
  ```
  It means:
  ```text
  data[0]
  data[1]
  data[2]
  data[3]
  ```

- **Mixed arrays**: SystemVerilog allows both together.
  ```systemverilog
  logic [7:0] memory[4];
  ```
  Meaning:
  ```text
  memory[0] - 8 bits
  memory[1] - 8 bits
  memory[2] - 8 bits
  memory[3] - 8 bits
  ```

### Question: Explain `logic [7:0] mem[16];`

- `mem` has **16 elements** (indexed as `0` to `15`).
- Each element is **8 bits wide**.
- It represents a memory with **16 locations**, each storing **1 byte**.

---

## Structures

Group different datatypes into a single variable. Best example: student details.

### Named Structure (`typedef`)

In a structure we would otherwise need to define the structure for every student (for example, if there are 50 students we would need to define the structure 50 times). `typedef` rectifies that disadvantage by adding another name:

```systemverilog
typedef struct {
  int         roll_no;
  byte        age;
  logic [7:0] marks;
} student_t;

student_t s1;
student_t s2;
student_t s3;
```

Just these lines repeat — that's all.

### Packed Structure

We include packed fields inside the structure using the `packed` keyword:

```systemverilog
typedef struct packed {
  logic [7:0] addr;
  // ...
} packed_t;
```

### Unpacked Structure

This stores each field separately — simply do not use the `packed` keyword:

```systemverilog
typedef struct {
  logic [7:0] addr;
  // ...
} packet_t;
```

---

## Enumeration (`enum`)

It is a user-defined datatype that gives meaningful names to a set of constant values. Instead of `state = 0;`, we can write `state = IDLE;`.

### Syntax

```systemverilog
enum {IDLE, READ, WRITE} state;
```

- It automatically assigns values as `IDLE = 0`, `READ = 1`, `WRITE = 2`.
- We can add custom values also, such as `IDLE = 3`.

### `enum` with `logic` Type

Usually specifies storage size (and can also use `typedef`):

```systemverilog
enum logic [1:0] {idle, read, write, done} state;
```

Values become: `idle = 00`, `read = 01`, `write = 10`, `done = 11`.

### For State Transitions

```systemverilog
initial begin
  state = IDLE;
  #10 state = READ;
  #10 state = WRITE;
  #10 state = DONE;
end
```

Simulation flow will be:

```text
time 0  - IDLE
time 10 - READ
time 20 - WRITE
time 30 - DONE
```
systemverilog_notes.md
Displaying systemverilog_notes.md.
~ also done youtube tutorials for data types,structure,union,typedef with real time example system verilog coding from vlsi for you


Arrays : collection of same datatypes 

Static arrays : an array whose size is fixed at compile time and cannot be changed during simulation

types: packed and unpacked arrays 
packed: just like vector in verilog eg : logic[3:0] a;
unpacked : int a[3:0]; declaring variable matters on both.

Dynamic array : an array whose size is changable during run time.
Before storing values, you must allocate memory with the new[] constructor. Until then, the array is empty (size() is 0).
systemverilog
module dynamic_array_demo;
  logic [7:0] pkt [];   // 1D dynamic array of 8-bit logic values

  initial begin
    // Allocate 4 elements (initialized to default: 'x for logic, 0 for int)
    pkt = new[4];
    pkt = '{8'h11, 8'h22, 8'h33, 8'h44};

    // Resize to 6 elements while keeping the existing 4 values
    pkt = new[6](pkt);
    pkt[4] = 8'h55;
    pkt[5] = 8'h66;

    foreach (pkt[i]) begin
      $display("pkt[%0d] = 0x%0h", i, pkt[i]);
    end

    // Free memory and reset size back to 0
    pkt.delete();
    $display("Size after delete = %0d", pkt.size());
  end
endmodule
