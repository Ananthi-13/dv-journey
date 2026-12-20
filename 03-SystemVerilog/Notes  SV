##System verilog : it adds powerful features for design verification , easier to create test benches, write assertions , randomize test cases , build reusable verificaiton environments .
##DATATYPES: 
>> logic , bit , byte , shortint , longint , int , integer , time.
logic: replaces uses of reg , easier to use than reg. declaring tha values for eg: logic a .
##FORMAT SPECIFIER
%b - binary 
%o - octal
%d - decimal
%h or %x - hexadecimal
%c - character(ASCII)
%s - string
%f - real number
%t  - simulation time
bit : a two state datatype eg: 0 or 1
>> faster than 4 state types
byte : an 8 bit signed datatype(-128 to 127)
shortint : a 16 bit signed integer (-32768 to 32767)
int : a 32 bit signed integer .used for loop variables,counters,calculations in verification.
longint: 64 bit signed integer.
integer:32 bit signed datatype
but in system verilog int is preferred.
time: stores simulation time as 64 bit value.
##SUMMARY ABOUT DATATYPES
Logic - unsigned 
Bit - unsigned
Time - unsigned
Byte - signed (2 state)
shortint - signed (2 state)
int - signed (2 state)
longint - signed (2 state)
integer - signed (4 state)

signed - +,-,0
unsigned - 0 or +

8 bit - byte
16 bit - shortint
32 bit - int,integer
64 bit - longint

Arrays - used to store multiple values of sane data type
logic arr[a];

Types of array: 
Packed array : stores bits next to each other eg : logic [0:7]data;

Unpacked array : stores multiple separate elements eg: logic data[8] ; 
it means data[0] 
data[1]
data[2]
data[3]

Mixed arrays : system verilog allows both together
eg : 
logic [7:0] memory[4]
meaning : 
memory[0] - 8 bits
memory[1] - 8 bits
memory[2] - 8 bits
memory[3] - 8 bits


>>>Question explain logic[7:0] mem[16];
mem has 16 elements (indexed as 0 to 15)
each element is 8 bits wide 
it represents a memory with 16 locations , each storing 1 byte

##STRUCTURES
>> group different datatypes into single variable .
best example student details .

Named structure (Typedef) : in structure we need to define structure for every student for eg if 50 students means we need to define structure for 50 times  . so Typedef rectify that disadvantage by adding another name for example : typedef struct { int roll_no;byte age;logic [7:0]marks; } student_t; student_t s1; student_t s2; student_t s3; just this lines repeats ... thats all . this is t
enum witypedef.

packed structure : that is simple we include packed array inside structure . inside typedef struct packed { logic [7:0] addr; .... } packed_t;

unpacked structure: this stores each field  separately . defined as typedef struct { logic [7:0] addr; ...} packet_t; simply not use the packed keyword.

##ENUMERATION(enum) :
It is a user defined datatype , that lets meaningful names to set of constant values. instead of state=0; we can write state =idle;
SYNTAX : enum {IDLE,READ,WRITE} state;
it automatically assigns values as idle =0,read=1,write=2;
we can add custom values also by idle=3;

enum with logic type : usually storage size .
 eg: enum logic[1:0] { idle,read,write,done } state;    values becomes : idle 00,read 01,write 10,done 11.
 also use type def 

 for state transitions : 
 initial begin 
    state=IDLE;
    #10 state = READ;
    #10 state = WRITE;
    #10 state = DONE;
    end 
    Simulation flow will be 
    time 0 - IDLE 
    time 10 - READ 
    time 20 - WRITE 
    time 30 - DONE
