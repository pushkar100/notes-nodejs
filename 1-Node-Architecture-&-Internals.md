# NodeJS Internals

## Intro

This is what is covered in this [NodeJS Internals course](https://www.udemy.com/course/nodejs-internals-and-architecture) 

### Architecture

There are two important pieces to NodeJS architecture:
1. **`V8` engine**: The JavaScript runtime engine. JavaScript is interpreted and even compiled (JIT compilation) and executed
2. **`libuv`**: This is the I/O library for NodeJS. Anything to do with I/O such as disk access, DNS, TCP, UDP, HTTP, and so on

The whole thing is managed by the **event loop**! We need to understand each phase of it!

### Internals

How does **Libuv** itself work?
- How does I/O work?
- How does Network I/O work?
- How do protocols like HTTP work? How does TLS work?
- How is a Node server exactly spun up?
- Node **streams** protocols!
- Processes, workers threads, and spinning up your own processes!

### Optimisations and performance tips

Only when you understand NodeJS architecture and internals can you write optimal code!
- What happens when only deep JS knowledge does not take you there? You need NodeJS knowledge!

### Hands-On Networking 

- Set up wireshark and Proxy/Reverse proxy with NodeJS (Understand N/W bottlenecks)
- Understand Man In The Middle attacks (MITM)

## NodeJS Architecture

What are the "building blocks" that execute NodeJS? The two main parts are the `V8` engine (JS execution itself) and the `libuv` (Essentially, how can NodeJS talk to the outside world i.e do I/O)? We need to understand the main module, event loop, timers, phases, and so on.

### Interpreted languages and V8

**Machine code**
- This is the lowest level of code, directly understood by the underlying OS
- This is the code that gets executed on the OS
- The ***catch***: It is specific to the CPU since every CPU has a different instruction set (Ex: ARM, Intel x86, Apple M1)
- There are broadly two categories of instructions:
	1. **RISC (Reduced Instruction Set Computer)**: Simple instruction set. For complex instructions, you need to combine many of the simple instructions. Instruction overhead and CPU usage are low. Ex: ARM is known for RISC and most mobile phones (Low CPU power usage)  use it
	2. **CISC (Complex Instruction Set Computer)**: Complex instruction set where even a single instruction can do many complex things (variable length instruction). This uses a lot of CPU power.

```
 MACHINE CODE (CPU-Readable)
 ---------------------------------------------
 |  Binary:                                  |
 |  10111001 00000101                        |
 |  00010101 00001010                        |
 |  11001011 00001111                        |
 |                                           |
 |  Hexadecimal:                             |
 |  B9 05 15 0A CB 0F                        |
 ---------------------------------------------
                       |
                       |
     +-----------------------------------+
     |        CPU (ARM, x86, M1)         |
     +-----------------------------------+
     | Directly processes the 1s and 0s. |
     | Every CPU has a unique language.  |
     +-----------------------------------+
```

**Assembly code**
- This is the closest abstraction to machine code. It is still similar to it
- The ***catch***: It is still sometimes CPU specific
- Easier to write but still difficult compared to High-level languages

```
Task: Multiply two numbers (A and B)

+---------------+
| 1. LOAD A     | ---> Simple, fixed-length step
+---------------+
| 2. LOAD B     | ---> Simple, fixed-length step
+---------------+
| 3. MULTIPLY   | ---> Math operation only
+---------------+
| 4. STORE      | ---> Simple, fixed-length step
+---------------+
```

**High Level languages**
- HLL are more abstracted languages that hide complexity! Ex: C, C++, Java
- It has concepts that humans understand like data types, operators, functions, classes, etc.
- The ***catch***: HLL code is not understood by CPUs to execute directly
	- HLLs need to be ***compiled*** and ***linked*** (Although most compilers do both in one go such as GNU and GCC)
	- **Compilation**: Process of turning HLL code to Machine code. 
		- ***Note***: There could be multiple "reference files" from the main file. So, the compiler needs to find all those files referenced as well and create something known as an ***object file*** for each
	- **Linking**: This is the process of combining all the compiled files, i.e object files, and creating a ***single executable file*** (Ex: `.exe` on windows machines, `.out` file for C programs) which might have some additional headers containing the metadata on the linking
- **C, C++** are examples of Compiled languages

*(If you design a HLL then it is on you to build a compiler too for it)*

```
=========================================================
               HIGH-LEVEL LANGUAGES (HLL)
=========================================================
  (Abstract, Human-Readable: C, C++, Java)
  (Uses: Data types, Operators, Functions, Classes)

    [ main.c ]       [ helper.c ]      [ math.c ]
   (Main File)       (Ref. File)       (Ref. File)
        |                 |                 |
        |                 |                 |
+-------------------------------------------------------+
|                      COMPILATION                      |
|  (Translates HLL code, which CPUs cannot understand,  |
|   into CPU-readable Machine Code for each file)       |
+-------------------------------------------------------+
        |                 |                 |
        V                 V                 V
   [ main.obj ]     [ helper.obj ]    [ math.obj ]
   (Object File)     (Object File)    (Object File)
        \                 |                 /
         \                |                /
          \               |               /
+-------------------------------------------------------+
|                        LINKING                        |
|   (Combines all object files and external libraries)  |
+-------------------------------------------------------+
                          |
                          V
             [ program.exe  OR  a.out ]
             (Single Executable File)
                          |
                          V
                 +-----------------+
                 |       CPU       |
                 | (Executes Code) |
                 +-----------------+
```

**Interpreted languages**
- Compiled languages execute quickly on a CPU since they are just machine code!
- The ***catch***: Machine code is specific to each CPU architecture, i.e ARM m/c cannot run on Intel X86 m/c, so we have to write a compiler for each machine the HLL is intended to run on1
- The ***solution***: How can we ***write our program once and run it everywhere***? This was in fact the philosophy and marketing for Java
	- Such HLLs are provided with a ***runtime*** built for *each* of the machines (Ex: `node.exe` runtime, `java.exe` runtime, `python.exe` runtime on say, Windows machines). The runtime is a program that executes on the machine. *Important: Your HLL program is not the executable in this case!*
	- The input/argument to this runtime is your HLL program. The runtime parses and executes your program for you on a system. For example, for C programs (not interpreted), you directly run the `.out` executable but for Java, we execute the runtime with the program we wrote as the argument: `java myjavaprog.jar` (Same for Python and Node)
- *Benefits of Interpreted Languages*: One need not worry about CPU architecture as long as they download the runtime for it to run the program on
- *Drawbacks of Interpreted Languages*: **Slower to execute than compiled languages**. Why? Compiled languages directly execute on the machine while *interpreted languages have the runtime traverse line by line and execute corresponding machine code to our HLL statements by setting an instruction for it on the CPU*. This adds overhead which makes it slower
- **Bytecode**: When runtime program traverses through our HLL program, it actually converts into something called "bytecode" which is easier and faster for it to interpret. It is essentially a corresponding set of instructions to our HLL program source (but maybe less human readable)
- *Interpreted language examples*: **Node, Java, Python**

```
=========================================================
                 INTERPRETED LANGUAGES
             "Write Once, Run Everywhere"
=========================================================

          [ Source Code (HLL: Java, Python, JS) ]
            (One codebase, no CPU-specific setup)
                             |
                             | 
                             V
                      [ Bytecode ] 
     (Intermediate format: Faster/easier for the 
      runtime to read than plain human-readable code)
                             |
       +---------------------+---------------------+
       |                     |                     |
       V                     V                     V
+-------------+       +-------------+       +-------------+
|   Runtime   |       |   Runtime   |       |   Runtime   |
| (e.g., JRE, |       | (e.g., JRE, |       | (e.g., JRE, |
| Node, Python|       | Node, Python|       | Node, Python|
| for Windows)|       |  for Mac/M1)|       | for Linux)  |
+-------------+       +-------------+       +-------------+
       |                     |                     |
       | Translates line-    | Translates line-    | Translates line-
       | by-line on the fly  | by-line on the fly  | by-line on the fly
       V                     V                     V
[ Intel x86 CPU ]      [ Apple ARM CPU ]     [ AMD x86 CPU ]


=========================================================
                      HOW IT WORKS
=========================================================

[+] THE EXECUTION:
    Your program is NOT the executable. The Runtime is!
    You launch the runtime and feed it your code:
    Ex: > java myjavaprog.jar
        > python script.py

[+] THE BENEFIT (Portability):
    You don't care about the underlying CPU architecture. 
    As long as the user downloads the correct Runtime 
    for their machine, your code will work.

[-] THE DRAWBACK (Speed):
    Slower than compiled languages. A compiled `.exe` 
    runs directly on the CPU. An interpreted language 
    requires the Runtime program to act as a middleman, 
    translating to machine code on the fly (overhead).
```

**Just In Time (JIT) compilation**
- Interpreting code for a runtime is slow. How can it make it faster?
- Many runtime programs try to optimise the code it is interpreting
- One method to do so is to identify reusable code and create methods for them. At least, create one set of repeatable instructions and store it in memory
- How can this reusable piece of code be stored?
	- The runtime's own code block cannot be used to insert text into since that is fixed/static for a process
	- The runtime process' **heap memory** is used! Here is where we can write to memory only during "runtime" i.e only during execution. The ***runtime create machine code*** for such reusable blocks. Now it is just a matter of ***placing the code in memory, marking it as executable*** and instructing the CPU to execute it *(Points the CPU counter to it)*
	- The flow is this:
		- A program is executed on the language's runtime on a particular machine
		- The runtime identifies reusable blocks, writes the mahcine code to the heap, and asks the CPU to execute that piece of memeory whenever needed
- **Benefits**: Faster execution as you are not interpreting everything but also compiling when the runtime starts! Optimizes interpreted languages to run faster as part of the code is compiled!
- Example of a runtime that does JIT compilation is JavaScript's/Node's **V8 Engine**

```
=========================================================
            JUST IN TIME (JIT) COMPILATION
=========================================================

          [ Source Code (e.g., JavaScript) ]
                         |
                         V
       +---------------------------------------+
       |      LANGUAGE RUNTIME (e.g., V8)      |
       |                                       |
       | 1. Interprets code normally           |
       | 2. Identifies "Hot" (reusable) code   |
       |                                       |
       |     +---------------------------+     |
       |     |      JIT COMPILER         |     |
       |     | (Compiles reusable blocks |     |
       |     |  into Machine Code during |     |
       |     |  execution)               |     |
       |     +-------------+-------------+     |
       +-------------------|-------------------+
                           |
                           | Writes Machine Code
                           V
       +---------------------------------------+
       |         RUNTIME HEAP MEMORY           |
       |                                       |
       | (Dynamic memory used because runtime's|
       |  own process code block is static)    |
       |                                       |
       |  [ Compiled Machine Code Block ] <----|-- Stored here
       +-------------------+-------------------+   for reuse
                           |
                           | Instructs CPU to execute
                           | this memory block
                           V
                   +---------------+
                   |      CPU      |
                   +---------------+

=========================================================
                      HOW IT WORKS
=========================================================

[?] THE PROBLEM: 
    Interpreting code line-by-line every time is slow.

[!] THE JIT SOLUTION:
    - The Runtime identifies reusable code blocks.
    - It translates these specific blocks into direct 
      Machine Code on the fly.
    - It places this Machine Code into the HEAP memory.
    - When that code block is needed again, the Runtime 
      skips interpretation and just tells the CPU to 
      execute that compiled memory block directly.

[+] THE BENEFITS: 
    Faster execution! It optimizes interpreted languages 
    by giving them the speed benefits of compiled code 
    for the most heavily used parts of the program.

[*] EXAMPLE: 
    JavaScript's V8 Engine uses JIT compilation.
```

**Garbage collection**
- Some languages expect the program to manage "garbage collection" (C, C++)
- Some do it for us (Go, Python, Java)
- ***Some implement it as part of code (NodeJS > V8 engine)***
	- Garbage collection is a part of the runtime
	- It "tags" every object and tracks it (every object not in use anymore will get a tag describing that status. So objects in memory i.e heap will all have a metadata/overhead because of such tags)
	- V8 uses a "mark and sweep" algorithm
	- Garbage collection ***slows down*** the execution of a program. How? When the runtime needs to garbage collect objects (sweep) then it holds locks on those objects, marks the memory addresses as free and usable, and removes the locks. So, any program referencing those memory blocks will need to wait because of the locks. This is one factor for slowness.

**V8 engine**
- This is a JavaScript runtime: Has **Just in Time (JIT)** Compilation
- Converts JavaScript to **ByteCode** and operates on it
- Implements the **Mark and Sweep** Garbage Collection
- Efficient memory heap management
	- JavaScript is dynamically typed
	- Because of this, we do not know how large objects can get
	- V8 uses **inline caching** to manage this

### How V8 stores data

1. It stores primitive data types on its **stack** (Ex: A number is always a double)
```js
/*
This is a primitive value, v8 detects that and stores it in the stack
*/
let  x  =  5;
```

2. It stores objects on the **heap**
	- Why? Because objects are dynamic. Their size keeps changing. Cannot store them on stack
	- JavaScript has *Objects* and *Arrays* but internally they are both treated as **objects**
	- How is an **object** (object or array) stored in V8?
		- It is stored as an object with the following information:
			1. Property keys/names: Stored in a *Property descriptor class*. It is a *"hidden class"*)
			2. Property values: Stored in a *Properties array*
			3. Array elements: Stored in an *Elements array*

```js
/*
This is an object, y is a pointer that is allocated in the stack
the object iself is allocated in the heap 
*/
let y = {"a": 10, "b": 20}; 

/*
Array is also an object, z is a pointer that is allocated in the stack
the object iself is allocated in the heap 
*/
let z = [90, 80]
```

Example:
```js
// 1. Objects in JS
y = { x: 90 } // "x" is stored in property descriptor class, 90 in properties array
// Ex: ["x"] and [90]. So when we find "y.x", it scans the attributes of p.d class and x is index 0. Now it fetches value at index 0 of properties array and returns 90!

// 2. Arrays in JS
[60, 70, 80] // These are stored in elements array as is [60, 70, 80] i.e index maintained (0 index is 60, 1 is 70, 3 is 80...)

// 3. Rare case:
{ a: 10, b: 20, 0: 30 } // a,b in property descriptor class, [10, 20] in named properties array, [30] in elements array (i.e 0 index is 30)
```

```
+-----------------------+               +---------------------------------------------+
|         STACK         |               |                    HEAP                     |
+-----------------------+               +---------------------------------------------+
|                       |               |                                             |
|  x = 5                |               |                                             |
|                       |               |                                             |
|                       |               |  { "a": 10, "b": 20 }                       |
|  y = [ * ]------------|-------------> |  +---------------------------------------+  |
|                       |               |  | Property Descriptor : ["a":0, "b":1]  |  |
|                       |               |  | Properties Array    : [10, 20]        |  |
|                       |               |  | Elements Array      : []              |  |
|                       |               |  +---------------------------------------+  |
|                       |               |                                             |
|                       |               |  [ 60, 70, 80 ]                             |
|  z = [ * ]------------|-------------> |  +---------------------------------------+  |
|                       |               |  | Property Descriptor : []              |  |
|                       |               |  | Properties Array    : []              |  |
|                       |               |  | Elements Array      : [60, 70, 80]    |  |
|                       |               |  +---------------------------------------+  |
|                       |               |                                             |
|                       |               |  { "a": 10, "b": 20, 0: 30 }                |
|  w = [ * ]------------|-------------> |  +---------------------------------------+  |
|                       |               |  | Property Descriptor : ["a":0, "b":1]  |  |
|                       |               |  | Properties Array    : [10, 20]        |  |
|                       |               |  | Elements Array      : [30]            |  |
|                       |               |  +---------------------------------------+  |
|                       |               |                                             |
+-----------------------+               +---------------------------------------------+
```

**Finding an element in an array is fast since the index in JS maps to the index of the array stored by V8**

**Finding a key's value from a JS object is SLOW!**
- We need to *linearly* scan the property descriptor class attributes (`O(n)`) to find the key and note down the index (Slow)
- Once we do that, we need to find the value in the properties array using the above index (`O(1)`) (Fast)

**V8 performs inline caching to speed object property access**
1. Whenever it reads a key, it stores its index in a hash table
2. Next time we need to access it, it looks it up in the hash table (`O(1)`) and then the properties array to get the value (`O(1)`) (Fast)
3. If hashing is fast, why can't we just maintain it always and not use the property descriptor hidden class?
	- *Answer*: Dynamically changing arrays and objects are not good for hashing! Hashing is good for fixed size data. If the size keeps changing, we need to change the hash table size and/or hash function too! This is complicated and V8 uses hashing smartly but it cannot completely replace the reliance on the property descriptors "hidden" class

```
+-----------------------------------------------------------+
|                    ARRAY ELEMENT ACCESS                   |
+-----------------------------------------------------------+
|                                                           |
|   arr[index] ========> [ Elements Array ] =======> Value  |
|                               |                           |
|                               | O(1)                      |
|                               V                           |
|                            [ Fast ]                       |
|                                                           |
+-----------------------------------------------------------+

+-----------------------------------------------------------+
|                  OBJECT PROPERTY ACCESS                   |
+-----------------------------------------------------------+
|                                                           |
|  [ DEFAULT PATH ]                                         |
|                                                           |
|   obj.key ===> [ Property Descriptor ]                    |
|                      |                                    |
|                      | O(n)                               |
|                      V                                    |
|                   [ Index ]                               |
|                      |                                    |
|                      | O(1)                               |
|                      V                                    |
|             [ Properties Array ] =======> Value           |
|                                             |             |
|                                             |             |
|                                             V             |
|                                          [ Slow ]         |
|                                                           |
|-----------------------------------------------------------|
|                                                           |
|  [ WITH INLINE CACHING ]                                  |
|                                                           |
|   obj.key ===> [ Hash Table Cache ]                       |
|                      |                                    |
|                      | O(1)                               |
|                      V                                    |
|                   [ Index ]                               |
|                      |                                    |
|                      | O(1)                               |
|                      V                                    |
|             [ Properties Array ] =======> Value           |
|                                             |             |
|                                             |             |
|                                             V             |
|                                          [ Fast ]         |
|                                                           |
+-----------------------------------------------------------+
```

### Node execution and the Event Loop

Node execution without anything asynchronous such as timers, File I/O, Network I/O:
1. Node is a C++ program that takes inputs
2. The first input is a JavaScript file
3. Node reads the file and interprets the JavaScript
4. JavaScript is interpreted line-by-line until it is done!

This is a simple scenario for a node program execution. However, such a program without I/O is rarely written.

The above programs execution sequence fails for the following scenarios (not exhaustive):
1. Timers: "Execute this code after X ms"
2. File I/O: "Read this file and execute when done"
3. Network I/O: "Listen on this port and execute when connection is accepted" or "Connect to a server and check for incoming data on a connection"

In such cases, *serial execution does not work*! To handle these cases, Node has something known as the **"Event Loop"**
- "Event" is a bunch of things happening
- JavaScript execution is **Single Threaded** (With caveats explained later)
- This mechanism along with the "Event Loop" makes it possible to have *asynchronous I/O* i.e non-blocking I/O
- Event Loop is a loop with a bunch of phases (cycle, repetitive)
- Each phase has a ***queue*** of **callbacks**
	- **Callback** is a function (a piece of code) in JavaScript that is getting triggered after a specific event is satisfied. Ex: After reading a file
	- A callback execution (whenever it executes) may register *more callbacks*, which get placed on the queue again
- The Node program *terminates when there are no callbacks left*

Example program execution:
```js
const fs = require("fs")

const x = 1;
const y = 2;
const z = x + y;

function timer1Callback() { console.log("timeout elapsed 1ms")}
function timer2Callback() {fs.readFile ("c.txt", readFileCCallback)}
function readFileCCallback() {console.log("read c after a second")}
function writeFileBCallback() {
        //setTimeout 1000ms
        console.log("write b.txt");
        setTimeout( timer2Callback,1000);
}
function readFileACallback(err, data ) {
        //writeFile b
        if (err) console.error(err)
        console.log("read a.txt" + data);
        fs.writeFile("b.txt", "test", writeFileBCallback);
}

fs.readFile ("a.txt", readFileACallback);
setTimeout(timer1Callback, 1); //setTimeout 1ms
```

Initial execution of the program:
```
+-----------------------------------------------------------------------+
|                       INITIAL EXECUTION PHASE                         |
+-----------------------------------------------------------------------+

[ GLOBAL MEMORY ]
  Variables: fs, x = 1, y = 2, z = 3
  Functions: timer1Callback, timer2Callback, readFileCCallback,
             writeFileBCallback, readFileACallback

+---------------------------+       +---------------------------+
|        CALL STACK         |       |     BACKGROUND TASKS      |
+---------------------------+       +---------------------------+
|                           |       |                           |
| [ setTimeout ]            | =====>| [ Timer (1ms) ]           |
|                           |       |   -> timer1Callback       |
+---------------------------+       |                           |
|                           |       |                           |
| [ fs.readFile ]           | =====>| [ Read "a.txt" ]          |
|                           |       |   -> readFileACallback    |
+---------------------------+       +---------------------------+
|                           |                     |
| [ Global Execution ]      |                     | (When finished)
|                           |                     V
+---------------------------+       +---------------------------+
                                    |      CALLBACK QUEUE       |
                                    +---------------------------+
                                    |                           |
                                    |  [ timer1Callback ]       |
                                    |  [ readFileACallback ]    |
                                    |                           |
                                    +---------------------------+
```

Assuming the timer executes first, here is how the callbacks from the queue are executed:
```
+-----------------------------------------------------------------------+
|                      CALLBACKS EXECUTION PHASE                        |
+-----------------------------------------------------------------------+

[ STEP 1 ]
+---------------------------+       +---------------------------+
|        CALL STACK         |       |      CALLBACK QUEUE       |
+---------------------------+       +---------------------------+
|                           |       |                           |
| [ timer1Callback ]        | <==== | [ timer1Callback ]        |
|                           |       | [ readFileACallback ]     |
+---------------------------+       +---------------------------+
     | 
     V (console.log "timeout elapsed 1ms")


[ STEP 2 ]
+---------------------------+       +---------------------------+
|        CALL STACK         |       |      CALLBACK QUEUE       |
+---------------------------+       +---------------------------+
|                           |       |                           |
| [ readFileACallback ]     | <==== | [ readFileACallback ]     |
|                           |       |                           |
+---------------------------+       +---------------------------+
     | (console.log "read a.txt")
     V
+---------------------------+       +---------------------------+
| [ fs.writeFile ]          | ====> |     BACKGROUND TASKS      |
+---------------------------+       +---------------------------+
                                    | [ Write "b.txt" ]         |
                                    |   -> writeFileBCallback   |
                                    +---------------------------+
                                                  |
                                                  V
[ STEP 3 ]                                +---------------------------+
+---------------------------+             |      CALLBACK QUEUE       |
|        CALL STACK         |             +---------------------------+
+---------------------------+             |                           |
|                           | <========== | [ writeFileBCallback ]    |
| [ writeFileBCallback ]    |             |                           |
|                           |             +---------------------------+
+---------------------------+       
     | (console.log "write b.txt")
     V
+---------------------------+       +---------------------------+
| [ setTimeout ]            | ====> |     BACKGROUND TASKS      |
+---------------------------+       +---------------------------+
                                    | [ Timer (1000ms) ]        |
                                    |   -> timer2Callback       |
                                    +---------------------------+
                                                  |
                                                  V
[ STEP 4 ]                                +---------------------------+
+---------------------------+             |      CALLBACK QUEUE       |
|        CALL STACK         |             +---------------------------+
+---------------------------+             |                           |
|                           | <========== | [ timer2Callback ]        |
| [ timer2Callback ]        |             |                           |
|                           |             +---------------------------+
+---------------------------+       
     |
     V
+---------------------------+       +---------------------------+
| [ fs.readFile ]           | ====> |     BACKGROUND TASKS      |
+---------------------------+       +---------------------------+
                                    | [ Read "c.txt" ]          |
                                    |   -> readFileCCallback    |
                                    +---------------------------+
                                                  |
                                                  V
[ STEP 5 ]                                +---------------------------+
+---------------------------+             |      CALLBACK QUEUE       |
|        CALL STACK         |             +---------------------------+
+---------------------------+             |                           |
|                           | <========== | [ readFileCCallback ]     |
| [ readFileCCallback ]     |             |                           |
|                           |             +---------------------------+
+---------------------------+       
     |
     V (console.log "read c after a second")


+-----------------------------------------------------------------------+
|                      ALL QUEUES EMPTY - IDLE                          |
+-----------------------------------------------------------------------+
```

### 1. The main module or Initial Phase

When a NodeJS program starts: It ***does not*** immediately go into the *event loop*. It has an **Initial phase**

```
        +-----------------------------+
        | INITIAL PHASE (MAIN MODULE) |
        +-----------------------------+
                       |
                       |
                       V
+-----------------------------------------------+
|                  EVENT LOOP                   |
|                                               |
|          +-----------------------+            |
|    +---> |           ?           |            |
|    |     +-----------------------+            |
|    |                 |                        |
|    |                 V                        |
|    |     +-----------------------+            |
|    |     |           ?           |            |
|    |     +-----------------------+            |
|    |                 |                        |
|    |                 V                        |
|    |     +-----------------------+            |
|    |     |           ?           |            |
|    |     +-----------------------+            |
|    |                 |                        |
|    |                 V                        |
|    |     +-----------------------+            |
|    |     |           ?           |            |
|    |     +-----------------------+            |
|    |                 |                        |
|    +-----------------+                        |
|                                               |
+-----------------------------------------------+
```

First, the main module loads and all the synchronous executions take place (i.e anything that is ***not*** a timer/IO/Network/FS call, etc) . Explained in detail below:

1. All main module (initial phase) code executes *synchronously* i.e linearly
	- This means callbacks only get *registered* but ***do not execute***
	- This also means that event loop (main loop) has not yet initialised!
	- ***This phase only runs once!***

```js
const x = 1;
const y = x + 1;
setTimeout( () => console.log("Should run in 1 ms", 1));

for (let i = 0; i < 900_000_000; i++);

console.log("Will this be printed first or last?");
```
```bash
# Output
Will this be printed first or last?
Should run in 1 ms 1
```

2. Required modules load before the main module
	- `require()`'ed modules load ***before*** the main one i.e execute their initial phase before main module ! *(We will explain what happens with ES6 `import`ed modules later - out of scope for this section)*
	- Modules loading other modules: Those other modules load first i.e execute their initial phase first!

***Tip***: Keep the initial phase (synchronous code & modules loaded / size of modules) short to improve node process or server spin up performance!

```js
// a.js
//. means from the point of the current __filename
require ("./b.js") 

console.log("loading module a")
for (let i = 0; i < 100000000; i ++);
console.log("end module a")
```
```js
// b.js
require ("./c.js") 

console.log("loading module b")
for (let i = 0; i < 1_000_000_000; i ++);
console.log("end module b")
```
```js
// c.js
console.log("loading module c")
for (let i = 0; i < 1_000_000_000; i ++);
console.log("end module c")
```
```bash
# output
loading module c
end module c
loading module b
end module b
loading module a
end module a
```

**Note**: `require()` is like a function call. So it respects its (1) *Position in the file* and (2) *Conditionals that it is a part of*. Example:

```js
// a.js
console.log("loading module a")
for (let i = 0; i < 100000000; i ++);
console.log("end module a")

require ("./b.js") 
```
```bash
# output
loading module a
end module a
loading module c
end module c
loading module b
end module b
```

Another example:
```js
// a.js
if (1 === 2) {
  require("./b.js");
}

console.log("loading module a");
for (let i = 0; i < 100000000; i++);
console.log("end module a");
```
```bash 
# output
loading module a
end module a
```

### 2. Timers phase

Once the initial phase is done, the event loop (main loop) begins executing. In this loop, the first phase is the **Timer phase**. This phase executes callbacks scheduled by `setTimeout()` and `setInterval()`. Additionally, these callbacks can execute before entering the event loop. This sometimes happens for `setTimeout(() => { ... }, 0)` outside the I/O loop.

Any timer (Ex: `setTimeout`) puts a *thread to sleep* (all this is managed by the underlying **`Libuv`** which calls OS' `sleep()`) for the prescribed amount of time. Since it is a sleep command, the OS is responsible for waking the thread/process up. After the time elapses, the thread gets woken up and the JavaScript for it is executed (Ex: callback is queued).

*Accuracy of timers in NodeJS*:
1. Since OS is responsible for waking up a sleeping process, it is quite accurate compared to JavaScript or V8 itself having something in-built (V8 process can get pre-empted and rescheduled)
2. However, the OS too does other scheduling of tasks, so it is ***not entirely accurate*** as one would expect! To be extremely accurate you need *Hardware timers* (extremely precise)

**Timer phase notes**:
* It is the *First phase* in the loop
* It is managed by Libuv (An underlying library within Node)
* Timer callbacks get scheduled, **sorted by duration** (Note: timer registration and timer scheduling usually at once but need not be so always, there can be a short delay between the two)
* It is ***not*** extremely accurate (Can be slowed down by other phases)

**How does a timer work? (*Implementation*)**
1. **Libuv maintains only one timer thread** (Efficient; Number of timer registrations do not matter)
	- In this, a time gets registered and scheduled by asking the OS to make the *thread `sleep()`*
	- *Important*: For the timer, only the **end time matters**. i.e if a timer is scheduled for 500ms then the timer thread is awakened after `(T + 500)` ms as that is the end time
2. Main loop keeps running even after the registration & scheduling (This is the async nature of JS, helps it to continue doing other tasks)
3. The OS wakes up after the scheduled time and **libuv marks the particular timer as "ready"**. (*Note: Libuv does not execute callbacks in the timer thread!*)
4. Main thread takes over, identifies the "Ready" callbacks and executes them! *(Same phase)*
5. **Important**: If multiple timers are set together, the OS wakes up for the smallest duration timer and then sleep again for the next smallest duration timer, and so on but each time, the delay set it is ***only the delta*** between the wake up time and the end time of the next timer!

*The OS is guaranteed to wake up the libuv thread after the elapsed time at least, never earlier!*

Example:
* Timers A, B, & C registered at T = 0 for 500, 100, and 950 ms, respectively
	* Scheduling also occurs at T = 0 (libuv)
	* End times: A = T + 500, B = T + 100, C = T + 950
	* Sorted durations: B, A, C
* OS puts the thread to sleep for 100ms
* OS wakes up the thread at T + 100. Libuv checks timers. Marks B as "ready"
* OS puts the thread to sleep for T + 500 - (T + 100) ms = 400ms (delta)
* OS wakes up the thread at T + 500. Libuv checks timers. Marks A as "ready"
* OS puts the thread to sleep for T + 950 - (T + 500) ms = 450ms (delta)
* OS wakes up the thread at T + 950. Libuv checks timers. Marks C as "ready"

```
=====================================================================
                      SINGLE TIMER THREAD LOGIC
=====================================================================

T = 0 ms
  |  [ Registers: A=500ms, B=100ms, C=950ms ]
  |  [ Sorted   : B(100), A(500), C(950)    ]
  |
  +=======[ Thread Sleeps for 100ms ]=======>
  |
T = 100 ms
  |  ** OS WAKES THREAD **
  |  -> Libuv marks B as "READY"
  |
  +=======[ Thread Sleeps for 400ms ]=======>  <-- DELTA (500 - 100)
  |
T = 500 ms
  |  ** OS WAKES THREAD **
  |  -> Libuv marks A as "READY"
  |
  +=======[ Thread Sleeps for 450ms ]=======>  <-- DELTA (950 - 500)
  |
T = 950 ms
  |  ** OS WAKES THREAD **
  |  -> Libuv marks C as "READY"
  |
  V
(All timers marked ready; Callbacks will be executed by main thread)
```

More examples:

```js
const timerCallback = (a, b) =>
  console.log(`Timer callback ${a} delayed by ${Date.now() - start - b}`);

const start = Date.now();
setTimeout(timerCallback, 100, "100 ms", 100); // Args: (fn, delay, [...fn_args])
setTimeout(timerCallback, 0, "0 ms", 0);
setTimeout(timerCallback, 1, "1 ms", 1);
setTimeout(timerCallback, 300, "300 ms", 300);
```
```bash
# output: Never fully accurate!
Timer callback 0 ms delayed by 1
Timer callback 1 ms delayed by 4
Timer callback 100 ms delayed by 1
Timer callback 300 ms delayed by 0
```

Ex 2:
```js
const timerCallback = (a, b) =>
  console.log(`Timer callback ${a} delayed by ${Date.now() - start - b}`);

const start = Date.now();
setTimeout(timerCallback, 100, "100 ms", 100);
setTimeout(timerCallback, 0, "0 ms", 0);
setTimeout(timerCallback, 1, "1 ms", 1);
setTimeout(timerCallback, 300, "300 ms", 300);

//the initial phase sync execute this code (which takes ~380 ms), waits for it to finish
//then goes to the timer phase and noticed all timers are ready, so it executes the 4 callbacks at once
for (let i = 1; i <= 1_000_000_000; i++);
```
```bash
# output
Timer callback 0 ms delayed by 278
Timer callback 1 ms delayed by 281
Timer callback 100 ms delayed by 182
Timer callback 300 ms delayed by 2
```
Ex 3: Calling setTimeout from within another setTimeout
```js
let start = Date.now();
const timerCallback = (a, b) => {
  console.log(`Timer callback ${a} delayed by ${Date.now() - start - b}`);
  start = Date.now();
  setTimeout(timerCallback, 1000, "1000 ms", 1000);
};

setTimeout(timerCallback, 1000, "1000 ms", 1000);
```
```bash
# output
Timer callback 1000 ms delayed by 1
Timer callback 1000 ms delayed by 1
Timer callback 1000 ms delayed by 0
Timer callback 1000 ms delayed by 2
Timer callback 1000 ms delayed by 2
...
^C
```

### 3. Pending / Delayed Callbacks phase

This is the next phase in the event loop.
* It is **not** the phase where your regular ready callbacks are executed!

This is a special phase to handle **low priority** callbacks such as TCP errors
* Imagine a TCP connection attempt
* In the success case, the success callback that is "ready" for it executes in a phase meant for it (we still haven't defined that phase) ***within the same iteration / tick***
* In the ***failure/error*** case, the ***error callback*** that is "ready" for it executes in this Pending/Delayed Callback phase ***BUT in the next iteration / next tick*** (Loop completes a cycle)
	* The error callback only gets scheduled in this phase, but executed in the next iteration
	* This is efficient, allowing us to handle errors we do not generally expect - So low priority after pending, successful callbacks execute!
	* In this callback, we can handle failures by adding retry logic and so on...

```
           [ TCP CONNECTION ATTEMPT ]
                       |
           +-----------+-----------+
           |                       |
      [ SUCCESS ]              [ ERROR ]
           |                       |
           V                       V
   +---------------+     +-------------------+
   |  Other Phase  |     |   PENDING PHASE   |
   |  (Executes    |     | (Schedules error  |
   |   SAME tick)  |     |  for NEXT tick)   |
   +---------------+     +-------------------+
                                   |
===================================|==================
           END OF CURRENT TICK     |
===================================|==================
                                   V
                         +-------------------+
                         |   PENDING PHASE   |
                         | (Executes error   |
                         |     NEXT tick)    |
                         +-------------------+
```

Ex 1:
```js
const net = require('net');
const fs = require(`fs`);

console.log(`START`);

const clientFail = new net.Socket();
const clientSuccess = new net.Socket();

// Connect to the server that exists (this is example.com)
clientSuccess.connect(80, '93.184.215.14', () => {
    console.log(`Connected to server at ${'93.184.215.14'}:${80}`);
});

// Connect to the server (fails)
clientFail.connect(9999,'192.168.4.21', () => {
    console.log(`Connected to server at ${'192.168.4.21'}:${9999}`);
});

// Handle errors
clientFail.on('error', (err) => {
    console.error(`Connection error: ${err.message}`);
});
// Handle errors
clientSuccess.on('error', (err) => {
    console.error(`Connection error: ${err.message}`);
});

console.log(`END`);
```
```bash
# output
START
END
Connected to server at 93.184.215.14:80
Connection error: connect ECONNREFUSED 192.168.4.21:9999
```

Ex 2: Even when the error occurs with the first connection attempt, the callback executes later (next iteration) while the successful attempt #2's callback executes first!
```js
const net = require('net');
const fs = require(`fs`);

console.log(`START`);

const clientFail = new net.Socket();
const clientSuccess = new net.Socket();

// Connect to the server (fails)
clientFail.connect(9999,'192.168.4.21', () => {
    console.log(`Connected to server at ${'192.168.4.21'}:${9999}`);
});

// Connect to the server that exists (this is example.com)
clientSuccess.connect(80, '93.184.215.14', () => {
    console.log(`Connected to server at ${'93.184.215.14'}:${80}`);
});

// Handle errors
clientFail.on('error', (err) => {
    console.error(`Connection error: ${err.message}`);
});
// Handle errors
clientSuccess.on('error', (err) => {
    console.error(`Connection error: ${err.message}`);
});

console.log(`END`);
```
```bash
# output
START
END
Connected to server at 93.184.215.14:80
Connection error: connect ECONNREFUSED 192.168.4.21:9999
```

**Exception**: Only if the *error* is on the **loopback address (`127.x.x.x`)** then the error callback executes in the *same loop* i.e it is not deprioritized to become a "pending/delayed callback". Ex:
```js
const net = require('net');
const fs = require(`fs`);

console.log(`START`);

const clientFail = new net.Socket();
const clientSuccess = new net.Socket();

// Connect to the server (fails)
clientFail.connect(80,'127.0.0.1', () => {
    console.log(`Connected to server at ${'127.0.0.1'}:${80}`);
});

// Connect to the server that exists (this is example.com)
clientSuccess.connect(80, '93.184.215.14', () => {
    console.log(`Connected to server at ${'93.184.215.14'}:${80}`);
});

// Handle errors
clientFail.on('error', (err) => {
    console.error(`Connection error: ${err.message}`);
});
// Handle errors
clientSuccess.on('error', (err) => {
    console.error(`Connection error: ${err.message}`);
});

console.log(`END`);
```
```bash
# output
START
END
Connection error: connect ECONNREFUSED 127.0.0.1:80
Connected to server at 93.184.215.14:80
```

### 4. Idle-Prepare phase

This is a phase that is **internal to node** in the event loop. User code has no effect on it.
* It is two steps in one phase and is handled by `libuv` similar to the Timer phase
* This phase is **not exposed to Node modules (main or others)** by default
* It can be overridden with C++ Node extensions

**Idle**:
* Not exactly idle (Idle from the point of view of the user code)
* Executes every iteration of the loop
* "Internal to Node" tasks are carried out here

**Prepare**:
* This step also executes every iteration (before the "Poll phase")
* It is used to ***initialise internal data structures to prepare for I/O***
* For example, if you open a socket connection then Node needs to open a control and assign file descriptors for the connection and its data
	* `epoll_ctl(9, EPOLL_CTL_ADD, 10)`
	* `epoll_ctl(13, EPOLL_CTL_DEL, 21)`
* We can view all these in a stack trace execution of a node program: **`strace -t -f -o outputfile.txt node script.js`** on Linux (**`fs_usage`** on Mac)

### 5. Poll phase

The ***most important*** phase! It retrieves new I/O events, executes I/O related callbacks (almost all with the exception of close callbacks, the ones scheduled by timers, and `setImmediate()`.

Two things happen:
1. **I/O is being polled** (It means socket connection listens, R/W to connections , accept connections, R/W to files, etc are being checked)
2. **Callbacks are executed** (It means if a file finished reading then execute the read callback, if the connection was established then execute the callback for it, if we started listening to a socket successfully then execute the listen callback). ***This does not apply to (ready) timers' callbacks which are executed in the Timer phase itself***

**Note (Important)**: Dynamic imports (**`import()`**) are also executed in this Poll phase!

**NOTE: Node is smart. If the I/O polling takes time (Ex: Reading a file might be deemed expensive by Node), it may choose to execute its corresponding callback (Ex: read callback) in the next iteration of the loop (next tick?) instead of within the same phase**

**How does I/O work in Node?**
* If you try to read a file or from a network connection then that call is by design blocking i.e **NODE WILL BLOCK in the Poll Phase**
* However, Node is smart! 
	* Node uses the underlying `libuv` to connect using other smaller libraries such as "epoll" / "kqueue" / "IOUring" (depends on the kernel) to ***open a thread that tell if some information has arrived and inform the main thread***
	* These libraries, operating on a separate Kernel thread, check if new information has arrived in a file identified by a file descriptor, be it for a file read or N/W connection, from the other process communicating. And, if there, it reports back to the main Node thread
	* Libuv uses `epoll_wait()` which allows it to wait for connection with a ***timeout***! *(**Remember**: In the Idle prepare phase, `epoll` did **already** assign control and file descriptors in anticipation of the concerned I/O)*. In this way, Node blocks *only momentarily* for CERTAIN types of I/O instead of forever. *This does not apply to callbacks with timers*
	* Imagine a network connection that takes forever, without this libuv's epoll mechanism, Node would be blocked forever too! Hence, Node tries to not block if there is other work


```
     [ INITIAL PHASE ]
   (File "Open" Step / Early Errors)
           |
           V
=============================================
           POLL PHASE (Event Loop)
=============================================
           |
           V
  +--------------------+        +--------------------+
  | 1. POLL FOR I/O    | <===== |   OS / KERNEL      |
  | - epoll_wait()     |        | - epoll / kqueue   |
  | - Timeout prevents |        | - Background check |
  |   infinite block   |        |   for R/W, Sockets |
  +--------------------+        +--------------------+
           |
           | (New Events)
           V
  +--------------------+
  | 2. EXECUTE QUEUE   |
  | - I/O Callbacks    |
  | - import() calls   |
  +--------------------+
           |
           V
      (Next Phase)
```

*Points*:
1. ***I/O in Node is always asynchronous*** (unless a synchronous I/O method is explicitly called) and Network I/O is implemented slightly differently from File I/O as we have many options (epoll/kqueue/IOUring); Depends on Kernel
3. ***I/O callbacks can be scheduled in any phase*** (Ex: If the poll phase's (1) I/O event step finds new data to read from a socket connection then that read callback is placed in the callback queue and is executed within this phase itself in the (2) Callback execution step)
4. ***I/O can be blocking or Non-blocking*** (Depending on how smartly Node checks for I/O events via the underlying Libuv library)
	* *An easy example for I/O blocking the main Node thread is when we "listen" to a socket connection. The listening needs to be continuous! Hence, Node will never terminate in such a case - until connection is closed - we stop listening!*

**Subtleness in Node (Salient points)**:
* *File R/W or Socket Connection Open*: When doing File R/W, the file is "opened" in the initial phase but not read or written to. Those happen in this Poll phase. ***This means that if a file or Socket connection "fails to open" (non-existent/corrupted/error) then the error callback is "marked ready to execute in the very next poll phase" by the initial phase of the same iteration!***

Ex 1:
```js
const fs = require(`fs`);

console.log(`START`);
const readFileCallback = (err, data) => {
  console.log(`readFileCallback ${data}`);
};
const f = "test.txt";
//in the intial phase this file will only be opened (not read)
//if it fails we immediately know, we add a callback in the poll queue with failure.
fs.readFile(f, readFileCallback);

console.log(`END`);
```
```bash
# output
START
END
readFileCallback hello world
```

Ex 2: 
```js
const fs = require(`fs`);

console.log(`START`);

const readFileCallback = (err, data) => {
  console.log(`readFileCallback ${data}`);
};

const timerCallback = () => {
  console.log("Timer callback");
};

// 'timerCallback' executes before 'readFileCallback' because the timer was already “ready”
// when Node got back to the timers phase, while the file read callback still
// had to wait for the I/O work to finish.
setTimeout(timerCallback, 100);

const f = "test.txt";
fs.readFile(f, readFileCallback);

//slow down the initial phase so that timer is "ready"
for (let i = 1; i <= 1000000000; i++);
//after the loop ends and initial phase is done, we enter the timer, ..., poll phase, ... and actually read the file (no callbacks ready)
console.log(`END`);
```
```bash
# output
START
END
Timer callback
readFileCallback hello world
```

Ex 3: Opening a non-existent file (Error case callback executed in the initial phase itself)
```js
const fs = require(`fs`);

console.log(`START`);

const readFileCallback = (err, data) => {
  console.log(`readFileCallback ${err} ${data?.length}`);
};

const f = "/it-just-doesntexist.txt";

//in the intial phase this file will only be opened (not read)
//the file exists, we get file desctiptor and prepare it (in the prepare phase)
//and then we actually do the read in the pollphase
fs.readFile(__filename, readFileCallback); // __filename is the current script that is executing! Always exists

//here we discover the file is not there , the initial phases adds a new callback
//to the poll queue with a rejected callback
//that is why this callback runs before the first..
fs.readFile(f, readFileCallback);

//slow down the initial phase
for (let i = 1; i <= 1000000000; i++);
//after the loop ends and initial phase is done, we enter the poll phase and see that there is one callback ready for us to process, nothing to read
console.log(`END`);
```
```bash
# output
START
END
readFileCallback Error: ENOENT: no such file or directory, open '/it-just-doesntexist.txt' undefined
readFileCallback null 953
```

Ex 4: Listening to a connection is a blocking I/O i.e blocking on the main thread (Node) (not a kernel thread opened to listen which allows Node to be unblocked to run other tasks)
```js
const net = require("net");

console.log("start");
//when passing only the port, the listener socket
//is created immediately in the initial phase
//the listening event however is fired in the main loop
//this means the console won't print "listening" but you will
//still be able to connect
const server = net.createServer(() => {}).listen(8080);
for (let i = 0; i < 10000000; i++);

server.on("listening", () => console.log("listening.."));

console.log("end");
```
```bash
# output
start
end
listening..
^C ---> Had to manually interrupt the Node process
```

Ex 4:
```js
const net = require("net");

console.log("start");
// When passing only the port, the listener socket
// is created immediately in the initial phase
// the listening event however is fired in the main loop
// this means the console won't print "listening" but you will
// still be able to connect

// The moment you add a host parameter, node needs to resolve it
// which takes time so this happens during the event loop (poll phase)
// here since we need DNS we need to defer it to the poll phase
const server = net.createServer(() => {}).listen(4000, "127.0.0.1");
for (let i = 0; i < 100000000; i++);

server.on("listening", () => console.log("listening.."));

console.log("end");
```

### 6. Check phase

"Check" is a phase to execute things while waiting! It is given to the user to schedule callbacks using `setImmediate`.

- Executes code right after the poll phase
- Poll phase might (1) Listen to an I/O event & execute its callback [OR] (2) Listen to an I/O event that is expensive and choose to execute its corresponding callback in the next iteration (Busy)
- Whether Poll phase completes executing I/O callbacks or not (busy), "check" phase will always execute callbacks set to it! Hence, this is a way to make callbacks **deterministic** (deterministic outcome) - Always executed "after poll" and "before timeout". 
	- Timers are non-deterministic (`setTimeout`/`setInterval` callbacks). Reason: If the kernel is doing something or Node itself is busy in another phase, the callback does not get marked ready and executed in the same iteration (pushed to the next). But, `setImmediate` is always executed in the current loop's "check" phase.

**setImmediate** in Node: `setImmediate(callback)`  schedules a callback to run in the check phase of the event loop.

It does not run immediately. It waits until:

-   The current synchronous code finishes (initial phase)
-   The event loop reaches the "check" phase

```
[ Current Synchronous Code ]  <-- Code runs first
             |
             v
.====== EVENT LOOP ======,
|                        |
|   (1) Timers Phase     |  <-- setTimeout() 
|          |             |      (Non-deterministic: might get pushed
|          v             |       to next loop if kernel/Node is busy)
|                        |
|   (2) Poll Phase       |  <-- I/O Events
|          |             |      (Executes I/O callbacks, or defers 
|          v             |       them if it gets too busy)
|                        |
|   (3) Check Phase      |  <-- setImmediate()
|          |             |      (Deterministic: ALWAYS executes here 
|          v             |       right after the Poll phase)
|                        |
'========================'
       (Loops back)
```

Ex 1: If a file exists, it opens it in the "initial phase" but reading is for the "poll" phase which might consider readign a file expensive and place the read callback execution for the next iteration of the loop. However, setImmediate will still execute in the same iteration.
```js
//example where the initial phase is long and there is a readfile
const fs = require(`fs`);

console.log(`START`);

const readFileCallback = (err, data) => {
  console.log(`readFileCallback ${data}`);
};

const f = "test.txt";
//in the intial phase this file will only be opened (not read)
//if it fails we immediately know, we add a callback in the poll queue with failure.
fs.readFile(f, readFileCallback);
setImmediate(() => console.log("setImmediate called"));

//slow down the initial phase
for (let i = 1; i <= 100000000; i++);
//after the loop ends and initial phase is done, we enter the poll phase and actually read the file (no callbacks ready)
console.log(`END`);
```
```bash
# output
START
END
setImmediate called
readFileCallback hello world
```

Ex 2: If a file does not exist, it errors out in the "initial phase" itself and its error callback executes in the current iteration's poll phase itself
```js
//example where the initial phase is long and there is a readfile
const fs = require(`fs`);

console.log(`START`);

const readFileCallback = (err, data) => {
  console.log(`readFileCallback ${data}`);
};

const f = "does_not_exist.txt";
//in the intial phase this file will only be opened (not read)
//if it fails we immediately know, we add a callback in the poll queue with failure.
fs.readFile(f, readFileCallback);
setImmediate(() => console.log("setImmediate called"));

//slow down the initial phase
for (let i = 1; i <= 100000000; i++);
//after the loop ends and initial phase is done, we enter the poll phase and actually read the file (no callbacks ready)
console.log(`END`);
```
```bash
# output
START
END
readFileCallback undefined
setImmediate called
```

Ex 3: Timer callbacks' execution is non-deterministic
```js
// 06-check/061-setImmediatevstimer.js
// timeout_vs_immediate.js
// if lib_uv thread got delayed for
// any reason (kernel/os issue)
// setImmedaite will run first
// so this output is indetermistic
setTimeout(() => {
  console.log("timeout");
}, 0);

setImmediate(() => {
  console.log("immediate");
});
```
```bash
# output:
➜  node-course-content git:(main) ✗ node 06-check/061-setImmediatevstimer.js
immediate
timeout
➜  node-course-content git:(main) ✗ node 06-check/061-setImmediatevstimer.js
timeout
immediate
➜  node-course-content git:(main) ✗ node 06-check/061-setImmediatevstimer.js
immediate
timeout
```

Ex 4:
```js
// timeout_vs_immediate.js
//here nothing runs in the inital phase
//both callbacks will be scheduled only after the read is successful (or failed)
//ie in the poll phase.. we schedule the timer 
//and then the check immediate
//following the loop the output is always deterministic 

const fs = require('fs');

fs.readFile(__filename, () => {
  setTimeout(() => {
    console.log('timeout');
  }, 0);
  setImmediate(() => {
    console.log('immediate');
  });
});
```
```bash
# output
➜  node-course-content git:(main) ✗ node 06-check/062-setImmediatevstimer_deter.js
immediate
timeout
➜  node-course-content git:(main) ✗ node 06-check/062-setImmediatevstimer_deter.js
immediate
timeout
➜  node-course-content git:(main) ✗ node 06-check/062-setImmediatevstimer_deter.js
immediate
timeout
➜  node-course-content git:(main) ✗ node 06-check/062-setImmediatevstimer_deter.js
immediate
timeout
➜  node-course-content git:(main) ✗ node 06-check/062-setImmediatevstimer_deter.js
immediate
timeout
``` 

### 7. Close phase

*(Last phase in the loop)*

This is the phase where the "close" callbacks are executed. These are callbacks associated with File close, Network `socket.close` (Ex: TCP connection close), etc which are still I/O operations. It is essentially a *clean up* phase
 
*Why do we have a separate, later phase for close callbacks?*
* Close callbacks are de-prioritised. Why? It is because closing a connection can take long (Ex: 4 way TCP handshake) and we want to run other important callbacks in the poll phase before this in the close phase
* Close callback still executes before the "pending callbacks" phase in the next iteration because that is meant for error callbacks and we can retry the connection, etc in that phase. So, it is pushed to the next iteration i.e even less priority than a close

```
.========= EVENT LOOP (Current Iteration) =========.
|                                                  |
|  ... (Timers Phase, Pending CB, Idle-Prepare)    |
|          |                                       |
|          v                                       |
|  ( ) Poll Phase          <-- High priority I/O   |
|          |                   executes here.      |
|          v                                       |
|  ( ) Check Phase         <-- setImmediate()      |
|          |                                       |
|          v                                       |
|  ( ) Close Phase         <-- Cleanup Phase       |
|                              (File close,        |
|                               socket.close)      |
|                              * De-prioritized    |
|                              * Runs last because |
|                                TCP 4-way hand-   |
|                                shakes are slow.  |
'=================================================='
                          |
     [ Current Loop Ends / Next Loop Begins ]
                          |
                          v
.========= EVENT LOOP (Next Iteration) ============.
|                                                  |
|  ( ) Timers Phase                                |
|          |                                       |
|          v                                       |
|  ( ) Pending Callbacks   <-- Errors / Retries    |
|          |                   (Even lower priority|
|          v                    than close phase)  |
|                                                  |
|  ... (Poll Phase continues)                      |
'=================================================='
```

Ex:
```js
//example where pending callbacks are scheduled in a different phase.
const net = require("net");
console.log(`START`);
// Create a client
const clientSuccess = new net.Socket();

// Connect to the server that exists (this is example.com)
clientSuccess.connect(443, "8.8.8.8", () => {
  console.log(`Connected to server at ${"8.8.8.8"}:${443}`);
});
//destroy the connection after 5 seconds
setTimeout(() => clientSuccess.destroy(), 5000);
// Handle close events
clientSuccess.on("close", () => {
  console.error(`Connection closed.`);
});

//slow down the initial phase
for (let i = 1; i <= 500000000; i++);
//after the loop ends and initial phase is done, we enter the poll phase and actually read the file (no callbacks ready)
console.log(`END`);
```
```bash
# output
START
END
Connected to server at 8.8.8.8:443
Connection closed.
```

### Next Tick

**What is `process.nextTick`?** 
* **nextTick (`process.nextTick`)**: A VIP queue. Code placed here jumps the line and executes *immediately* after the current operation finishes, blocking the Event Loop from moving to its next phase until the queue is empty.
* Basically, ***next tick is executed after every phase of the loop, including the initial phase!***
* Every phase in the Node event loop has two parts: A **(A)** Libuv (C++ code) and a **(B)** JavaScript execution. To jump between the JavaScript of the previous phase and Libuv of the next, Node executes `nextTick` ***automatically*** and if you have a callback using `process.nextTick()`, it gets executed as part of this jump

**Benefits of `process.nextTick`**:
1. ***Priority workload***: If you want to execute something immediately, even before `setImmediate`, you can place it here! (Ex: This is one of the best ways to know exactly when the initial phase is done executing)
2. ***Promises*** are scheduled here too! (Explained in detail in the promises section)

**Why not `setTimeout(0)` for identifying the end of the initial phase?**:
* `nextTick()` of the initial phase executes even before the timer phase
* `nextTick()` is deterministic, similar to `setImmediate()`. It runs after every phase in the current loop without fail!

**More points**:
* It is *not* a phase: `nextTick` is a separate *queue* that sits between the phases
* The *Bridge*: Because the Event Loop is written in C++ (Libuv) and your callbacks are in JavaScript, Node has to cross a bridge between the two environments. Every time it crosses that bridge to move to the next phase, it stops and completely empties the `nextTick` queue first
* *Absolute Priority*: Because it runs immediately after the Initial Phase, a `process.nextTick` will always beat a `setTimeout(0)` (which has to wait for the Timers phase) and a `setImmediate` (which has to wait for the Check phase).

```
[ Initial Phase (Synchronous Code) ]
                 |
                 v
+====================================+
|         *** nextTick ***           | <-- VIP Queue: Runs before loop starts
|     (process.nextTick, Promises)   |     
+====================================+
                 |
                 v
.=========== EVENT LOOP =============.
|                                    |
|   (1) Timers Phase                 | <-- setTimeout(), setInterval()
|               |                    |
|      [ Libuv (C++) -> JS ]         |
|   +----------------------------+   |
|   |      *** nextTick ***      |   | <-- Queue empties completely
|   +----------------------------+   |
|               |                    |
|               v                    |
|   (2) Pending Callbacks Phase      | <-- Deferred I/O (e.g., TCP errors)
|               |                    |
|      [ Libuv (C++) -> JS ]         |
|   +----------------------------+   |
|   |      *** nextTick ***      |   |
|   +----------------------------+   |
|               |                    |
|               v                    |
|   (3) Idle, Prepare Phase          | <-- Internal Libuv usage only
|               |                    |
|      [ Libuv (C++) -> JS ]         |
|   +----------------------------+   |
|   |      *** nextTick ***      |   |
|   +----------------------------+   |
|               |                    |
|               v                    |
|   (4) Poll Phase                   | <-- Standard I/O callbacks
|               |                    |
|      [ Libuv (C++) -> JS ]         |
|   +----------------------------+   |
|   |      *** nextTick ***      |   |
|   +----------------------------+   |
|               |                    |
|               v                    |
|   (5) Check Phase                  | <-- setImmediate()
|               |                    |
|      [ Libuv (C++) -> JS ]         |
|   +----------------------------+   |
|   |      *** nextTick ***      |   |
|   +----------------------------+   |
|               |                    |
|               v                    |
|   (6) Close Phase                  | <-- Clean up (e.g., socket.close())
|               |                    |
|      [ Libuv (C++) -> JS ]         |
|   +----------------------------+   |
|   |      *** nextTick ***      |   |
|   +----------------------------+   |
|                                    |
'===================================='
                 |
           (Loops back)
```

**Danger!**:
* Do not schedule another `nextTick()` callback within an existing one. The new one will execute in the ***same tick, not the next one!***
* This can cause more processing in the same tick and delay the next phase (starve other tasks in subsequent phases)

Ex 1: 
```js
console.log("start");
for (let i =0; i< 100000000; i++);
console.log ("end");
setTimeout(()=> console.log("timer"), 0);
process.nextTick( ()=>console.log("nextTick()")) 
```
```bash
# output
start
end
nextTick()
timer
```

Ex 2: 
```js
console.log("start");
for (let i =0; i< 100000000; i++);
console.log ("end");
setTimeout(()=> {
    console.log("timer")
    process.nextTick( ()=>console.log("nextTick after timer")) 
 
}
, 0);
process.nextTick( ()=>console.log("nextTick after initial phase")) 


// timeout_vs_immediate.js
//here nothing runs in the inital phase
//both callbacks will be scheduled only after the read is successful (or failed)
//ie in the poll phase.. we schedule the timer 
//and then the check immediate
//following the loop the output is always deterministic 

const fs = require('fs');

fs.readFile(__filename, () => {
    console.log("read file.")
  setImmediate(() => {
    console.log('immediate');
    process.nextTick( ()=>console.log("nextTick after check phase")) 

  });
  process.nextTick( ()=>console.log("nextTick after poll phase")) 

});
```
```bash
# output
start
end
nextTick after initial phase
timer # <--- Assume timer is ready in the first iteration
nextTick after timer
read file.
nextTick after poll phase
immediate
nextTick after check phase
```

Ex 3: Dangers of `nextTick()` within a `nextTick()`
```js
console.log("start");
for (let i = 0; i < 100000000; i++);
console.log("end");
process.nextTick(() => {
  console.log("nextTick after initial phase");
  //danger! if you keep doing this it will
  //starve other phases
  process.nextTick(() => console.log("another nextTick "));
});

const fs = require("fs");

fs.readFile(__filename, () => {
  setImmediate(() => {
    console.log("immediate");
  });
});
```
```bash
# output
start
end
nextTick after initial phase
another nextTick 
immediate
```

Ex 4: 
```js
let val;
function test() {
  console.log(val);
}
//if we call test() directly
//the output is undefined
//if we call it through nextTick
//the output is 1 since val gets assigned to it in the initial phase before nextTick()
process.nextTick(test);
//test() // <-- leads to output undefined
//setTimeout( test, 0) // <-- leads to output 1 but non-determinstic execution after initial phase' nextTick
val = 1;
```
```bash
# output
1
```

Ex: 5: Promise callbacks are executed in the `nextTick()`!
```js
console.log("Start Initial phase");
const x = new Promise((resolve, reject) => resolve("hello"));

x.then((a) => console.log("resolved " + a));
console.log("End Initial phase");

setTimeout(() => console.log("timer"), 0);
```
```bash
# output
Start Initial phase
End Initial phase
resolved hello
timer
```

### How Promises work under the hood

Promises are just *syntactic sugar* over callbacks. Why? Callbacks can be messy to read and handle (Read about "Callback hell"). There are a few rules we need to understand:
1. ***The promise function is invoked synchronously and the object is returned immediately!*** (Ex: if `x = someFnReturningPromise()` in the initial phase then x contains a reference to the promise object returned immediately)
2. ***The promise callback, handling `resolve()`/`reject()`, is scheduled for & invoked in the next tick!*** : `process.nextTick()` (Ex: if you invoked a promise in the initial phase, its callback is executed in the next tick of the initial phase)
	* This basically means **`then()`** and **`catch()`** are executed in the next tick!

```
[ Current Execution Phase (e.g., Initial Phase) ]
                        |
                        v
.--------------------------------------------------.
| 1. Promise Creation                              |
|    (Syntactic sugar to avoid Callback Hell)      |
|                                                  |
|    * Executor function runs SYNCHRONOUSLY        |
|    * Returns Promise object IMMEDIATELY          |
|      (e.g., x = someFnReturningPromise())        |
'--------------------------------------------------'
                        |
                        | <-- resolve() or reject() occurs
                        v
+==================================================+
|               *** nextTick ***                   |
|                                                  |
| 2. Promise Resolution                            |
|    * .then() and .catch() callbacks sit here     |
|    * Executed immediately after the current      |
|      operation, before the next loop phase       |
+==================================================+
                        |
                        v
           [ Next Phase of Event Loop ]
```

Ex 1:
```js
console.log("Start Initial phase");
const x = new Promise((resolve, reject) => {
  console.log("Executor function - executes synchronously");
  resolve("hello"); // We are resolving it immediately (should go into initial phase's nextTick)
});
console.log("x:", x);

x.then((a) => console.log("resolved: " + a));
console.log("End Initial phase");

setTimeout(() => console.log("timer"), 0); // Assume this timer is ready in the first iteration of the event loop
```
```bash
# output
Start Initial phase
Executor function - executes synchronously
x: Promise { 'hello' }
End Initial phase
resolved: hello
timer
```

*We can **emulate** a Promise callback using `nextTick()`*:

Ex 2:
```js
console.log("Start Initial phase");
const x = (resolve, reject) => {
  console.log("Normal function - executes synchronously");
  process.nextTick(() => console.log("resolved: hello"));
};
x();
console.log("x:", x);

console.log("End Initial phase");

setTimeout(() => console.log("timer"), 0);
```
```bash
# output
Start Initial phase
Normal function - executes synchronously
x: [Function: x]
End Initial phase
resolved: hello
timer
```

#### How does async-await work?

Promises get rid of "Callback Hell" but still use callbacks in `then()` and `catch()`
* You still have callbacks
* Code is not readable synchronously

**Async-await**:
* It is still *syntactic sugar*, but over promises
* Every `await` *can only appear* inside an `async` function
* The return type of the `await` is the *resolved value* itself *(Not the reference to the promise object)*
* ***Everything after the await is logical part of the promise callback (then/catch/finally clause) and executed like it***

Ex:
```js
console.log("Start Initial phase");

function executePromise() {
  return new Promise((resolve, reject) => {
    console.log("Executor function - executes synchronously");
    resolve("hello"); // Handled in the nextTick
  });
}

async function test() {
  console.log("inside async function");
  const x = await executePromise();
  console.log("x: ", x);
  console.log("This part runs like inside a then() callback");
  console.log("This part too runs like the same");
  // If you had statements in catch() block of a try catch on this
  // await then it would run like it is a part of catch() callback
}

test();

console.log("End Initial phase");
setTimeout(() => console.log("timer"), 0);
```
```bash
# output
Start Initial phase
inside async function
Executor function - executes synchronously
End Initial phase
x: hello
This part runs like inside a then() callback
This part too runs like the same
timer
```

### What is the Microtask queue?

**Microtasks** or microqueues are `process.nextTick`. That's it!
* *(Macrotasks/microqueues or (simply tasks) are pretty much every other normal callback, I/O, `setTimeout`, `setImmediate`))*
* Each phase has `process.nextTick` (microtasks) and also has normal tasks which is the regular callbacks that are scheduled in that phase (macrotasks)

**Note**: This is why having promises chained or called continuously can starve **(1)** other phases AND **(2)** their callback execution (macrotasks)!

Ex:
```js
console.log("Start Initial phase");

function executePromise() {
  return new Promise((resolve, reject) => {
    console.log("Executor function - executes synchronously");
    resolve("hello"); // Handled in the nextTick
  });
}

const myPromise = executePromise();

// All these are QUEUED immediately and executed in the nextTick (of the initial phase)
myPromise
  .then((data) => {
    console.log("promise callback 1. Start of chain. Data: ", data);
    // Returns a promise by default, resolved (value of resolution: undefined)
  })
  .then((data) => {
    console.log("promise callback 2");
    return 10; // wraps what is returned in a promise
  })
  .then((data) => {
    console.log("promise callback 3. Data: ", data);
    throw new Error();
  })
  .catch((error) => {
    console.log("promise error callback.");
  });

// This will be second in the QUEUE
myPromise.then((data) =>
  console.log("Another chain on the same promise, Data: ", data),
);

console.log("End Initial phase");
setTimeout(() => console.log("timer"), 0); // Execute after all the promises
// This is because of the previous nextTick waiting to execute all promise callbacks
// since they were all queued up within that tick!
```
```bash
# output
Start Initial phase
Executor function - executes synchronously
End Initial phase
promise callback 1. Start of chain. Data:  hello
Another chain on the same promise, Data:  hello
promise callback 2
promise callback 3. Data: 10
promise error callback.
timer
```

### What is a top-level await?

Top-level `await`  exists in Node.js (since **v14** without experimental flags)

To use it, your file must be treated as an ES Module (ESM). You enable this by either setting `"type": "module"` in your `package.json` or by using the `.mjs` file extension. It does not work in traditional CommonJS (`require()`) files.

To logically think about how top-level await handles "callback execution," you can build directly on the Promise concept we just covered. When you use top-level `await`, Node.js essentially treats everything below the await statement as an invisible `.then()` callback:
1. **The Synchronous Top Half**: Everything from line 1 down to the actual `await` keyword executes **synchronously** during the Initial Phase of module evaluation
2. **The Yield (The Pause)**: When V8 (the JavaScript engine) hits the `await`, it immediately yields control back to the Event Loop. The module pauses its evaluation, allowing Node to go do other things (like handle incoming HTTP requests or execute other modules that don't depend on this one)
3. **The "Callback" (The Bottom Half)**: Once the awaited Promise resolves, V8 takes everything *after* the `await` statement, wraps it up logically like a Promise `.then()` callback, and schedules it in the micro-task queue (`nextTick`) to be executed

**Why this matters for Architecture**: Because a module with a top-level await halts its own evaluation, any *other module that imports it will also be forced to wait*
* If `ServiceB` imports `ServiceA`, and `ServiceA` has a **top-level** `await fetch(...)`, `ServiceB` cannot finish its own synchronous evaluation until ServiceA's network request completes. This is a powerful feature for ensuring a database connection is fully established before your server starts accepting routes, but it can also create initialization bottlenecks if used recklessly

```js
// --- SYNCHRONOUS MODULE EVALUATION ---
console.log("1. Module starts evaluating"); 
const dbUrl = process.env.DB_URL;

// --- THE PAUSE ---
// Execution stops here. Node goes back to the Event Loop.
const connection = await connectToDatabase(dbUrl); 

// ==========================================
// --- THE "CALLBACK" (Microtask Queue) ---
// Everything below this line is logically wrapped in a .then()
// and executes once the database connection resolves.

console.log("2. Database connected!");
export const db = connection;
```

### Require vs Import

Importing (requiring or importing) modules is useful. We do not need to maintain libraries and functions. However, we can still use them.

Importing (requiring or importing) still requires NodeJS to **(1)** Read the file from the filesystem, **(2)** Parse it, and **(3)** Execute it, all of which take time. Therefore, it is generally good to be aware of module sizes and load only the necessary modules.

When do modules load? It depends on the type of importing we do.

#### 1. Require

* `require()` is *CommonJS* syntax. This importing mechanism was introduced along with Node and is still used today
* It loads *synchronously*
* It *mostly* loads in the 'Initial Phase' (Reason: It can be loaded from a Timer/IO poll callback too)
* It *supports conditionals*
* It can only be used within **`.js`** files

```
 [ Initial Phase (or any Callback) ]
               |
               v
  ( Code executes normally )
               |
               v
.------------------------------------------.
|   require("./a.js")                      |
|                                          |
|  1. Halts execution!                     | <-- SYNCHRONOUS
|  2. Reads a.js from disk                 |
|  3. Parses a.js                          |
|  4. Executes a.js immediately            |
'------------------------------------------'
               |
               | <-- Execution resumes only 
               v     after a.js is fully loaded.
  ( Rest of the code runs )
```

Ex:
```js
//.js supports both require and import
//.mjs only supports import

console.log("Start Initial phase");

//tip, require relative path works based on where the current execution is
console.log("file is  " + __filename);
require("./a.js");

const f = 100;
if (f == 110) {
  //this won't execute unless
  //condition is met
  console.log("Before requiring module  B");
  require("./b.js");
  console.log("After requiring module B");
}

const fs = require("fs"); // Loading of this module does not console log anything

fs.readFile(__filename, () => {
  console.log("Before requiring module D");
  require("./d.mjs");
  console.log("After requiring module D");
});

console.log("End initial phase ");
```
```bash
# output
Start Initial phase
file is  /Users/pushkar/Desktop/node-course-content/09-importvsrequire/090-require.js
--Begin module a
--End Module a
End initial phase 
Before requiring module D
--Begin module d
--End Module d
After requiring module D
```

#### 2. Dynamic import function

When loading a module using the `import()` function, a few things happen:
* It loads *asynchronously*
* The load *executes* in the **Poll phase** i.e scheduled like an I/O callback
	* It returns a *Promise*. Hence, that promise execution happens in the **next tick (after the poll phase)**
	* Since it returns a Promise, it can be awaited to provide a synchronous experience
* It too *supports conditionals*
* It can be used with both **`.js`** and **`.mjs`** (ECMAScript (ESM) Modules)

```
 [ Initial Phase (or any Callback) ]
               |
               v
.------------------------------------------.
|   import("./b.mjs")                      |
|                                          |
|  1. DOES NOT halt execution.             | <-- ASYNCHRONOUS
|  2. Asks Libuv to fetch b.mjs.           |
|  3. Returns a pending Promise instantly. |
'------------------------------------------'
               |
               v
  ( Rest of the synchronous code finishes )
               |
               v
.======== EVENT LOOP ========.
|                            |
|        [ Poll Phase ]      |
|              |             |
|  * I/O finishes reading    | 
|    b.mjs from disk.        |
|  * b.mjs is executed here. | <-- FILE LOADED/EXECUTED
|  * The Promise resolves.   |
|                            |
'============================'
               |
               v
       [ nextTick Queue ]
               |
  * .then() or await "callback" 
    executes with the module data.
```

Ex:
```js
console.log("Start Initial phase");

import("./a.js"); // Executed like a Poll phase callback

function loadModule() {
  console.log("before importing module B");
  const x = import("./b.mjs"); // Callback in Poll phase, Returns a promise
  console.log(x);
  console.log("after importing module B");
}

console.log("Before calling B");
loadModule();
console.log("After calling B");

setTimeout(() => console.log("timer"), 0);

const fs = import("fs"); // Executed like a Poll phase callback

fs.then((fs) => {
  fs.readFile("a.mjs", () => {
    console.log("read file done");
    setImmediate(() => console.log("immediate"));
  });
});

console.log("End initial phase");
```
```bash
# output
Start Initial phase
Before calling B
before importing module B
Promise { <pending> }
after importing module B
After calling B
End initial phase
timer
read file done # Note: This occurred before loading module a / b because it was ready earlier in this run
# Loading a and b modules took more I/O time in this run and their I/O events came back later (pushing import I/O callback execution to the next iteration)
immediate
--Begin module a
--End Module a
--Begin module b
--End Module b
```

Ex 2: With async-await
```js
console.log("Start Initial phase");

const fs = require("fs"); // synchronously imported but does not log anything during the require

import("./a.js"); // asynchronously imported (poll phase execution + promise return)

async function loadModule() {
  console.log("before importing module B");
  await import("./b.mjs"); // poll phase execution + promise value return
  console.log("after importing module B"); //this will be executed last (as it is treated like a callback to await returned promise)
}

console.log("Before calling B");
loadModule();
console.log("After calling B");

setTimeout(() => console.log("timer"), 0);

fs.readFile(__filename, () => {
  console.log("read file done");
  setImmediate(() => console.log("immediate"));
});

console.log("End initial phase");
```
```bash
# output
Start Initial phase
Before calling B
before importing module B
After calling B
End initial phase
timer
read file done # Note: This occurred before loading module a / b because it was ready earlier in this run
# Loading a and b modules took more I/O time in this run and their I/O events came back later (pushing import I/O callback execution to the NEXT iteration)
immediate
--Begin module a
--End Module a
--Begin module b
--End Module b
after importing module B
```

#### 3. Static import declaration

Static imports are the ones that follow the style: **`import ... from ...;`**. This way of loading is completely different
* It loads immediately, even **before the initial phase**
	* You can assume these static imports are *hoisted and imported* before the initial phase
* Works with **`.mjs`** only **OR** `.js` only if `"type": "module"` is set in your `package.json`
* It **fails** (compiler error) if loaded *conditionally*! Will throw an error

```js
if (1=2 ) { // Conditionals not supported
	import X from "./c.mjs"; // ERROR! ❌
	console.log(X)
}
```

```
.==========================================.
|    STATIC PARSING PHASE (Pre-execution)  |
|                                          |
|  V8 scans the file and finds:            |
|  import c from "./c.mjs"                 |
|                                          |
|  1. Completely ignores its location.     | <-- HOISTED
|  2. Fetches and executes c.mjs before    |
|     anything else happens.               |
|  3. Cannot be placed inside an 'if'.     |
'=========================================='
               |
               | <-- Module 'c' is in memory.
               v
  [ Initial Phase Begins ]
               |
               v
  console.log("start");
  console.log(c); // Data is already here!
```

Ex: 
```js
console.log("start");

if (1 == 2) {
  const a = import("./a.js");
  console.log(a);
}

setTimeout(() => console.log("timer"), 0);

const b = await import("./b.mjs");
console.log(JSON.stringify(b));

import c from "./c.mjs";
console.log(JSON.stringify(c));

process.nextTick(() => console.log("Initial phase end."));
console.log("end");
```
```bash
# output
--Begin module c
--End Module c
start
--Begin module b
--End Module b
{"default":{"test":"testb"}}
{"test":"testc"}
end
Initial phase end.
timer # Note: Timer could have been executed before module 'b' load but in this case,
# the timer phase did not mark it 'ready' in the earlier iteration.
# Hence, executed in the next iteration
```

#### Comparison between the loaders

| Criteria | `require()` (CommonJS) | Dynamic `import()` | Static `import ... from ...` |
| :--- | :--- | :--- | :--- |
| **1. History & Introduction** | Introduced in 2009 with Node.js. Created because JavaScript had no native module system, and server-side code needed a way to split and share logic. | Introduced in ES2020 (Node v13+). Created to allow conditional, on-demand asynchronous loading, and to act as a bridge allowing CommonJS files to load ES Modules. | Introduced in ES2015 (ES6) and adopted by Node.js later. Created to provide an official, universally standardized, and statically analyzable module system. |
| **2. File Format Support** | `.js` (in CommonJS mode), `.cjs`, and `.json`. *(Cannot require `.mjs` files).* | Works everywhere: `.js`, `.cjs`, and `.mjs`. Can import both CommonJS and ES Modules dynamically. | `.mjs`, or `.js` (only if `"type": "module"` is set in your `package.json`). |
| **3. Execution Flow** | **Synchronous.** Halts the thread, reads the file from disk, and executes it exactly where the statement is placed at runtime. | **Asynchronous.** Evaluates at runtime, schedules the file read as an I/O task in the Event Loop's Poll Phase, and returns a Promise. | **Hoisted & Pre-parsed.** Statically analyzed and executed completely before the main Initial Phase of your script even begins. |
| **4. Best Use Case** | Legacy Node.js codebases, quick scripting, or when you need to load JSON configurations synchronously during server startup. | Lazy loading heavy dependencies to speed up boot times, loading modules conditionally (inside `if` blocks), or importing ESM files into older CommonJS scripts. | Modern application architecture. It is the standard for modern JS, enables tree-shaking (removing dead code), and allows bundlers to aggressively optimize code. |
| **5. Drawbacks** | Blocks the main thread (dangerous if used dynamically inside an active API route). Difficult for bundlers to tree-shake. Not natively supported in web browsers. | Requires asynchronous handling (`await` or `.then()`). Slightly heavier runtime execution cost since it must pass through the Event Loop. | Cannot be loaded conditionally. Must sit at the top level of the file. If an import fails (e.g., missing file), the entire application crashes before executing line 1. |

### Packages in Node

A Node application is generally built out of many modules which form a dependency graph. Most of these are third party functionality. We can do our own dependency management or rely on NPM (Better, recommended!)

When you init your application `npm init` you get a **`package.json`** in the root folder:
* It is a manifest (or metadata) of your application. (Version, name, description, dependencies, etc)
* It has a versioning system *for its dependencies* called "**semver**" (`major.minor.patch`). Packages when downloaded, follow the rules of semver:
	* `~` means you can change only the **patch** i.e fetch the latest patch (Ex: `~1.1.1` means it can download the latest `~1.1.x`)
	* `^` means you can change only the **minor** version i.e fetch the latest minor version (Ex: `~1.1.1` means it can download the latest `~1.x.x`)
	* No `~` or `^` means it uses the exact package version listed, always
* It only maintains the ***direct dependencies*** of a package / project

```json
{
  "name": "my-application",
  "version": "1.0.0",
  "description": "An example application demonstrating SemVer rules",
  "dependencies": {
    "lodash": "~4.17.21",
    "express": "^4.18.2",
    "mongoose": "8.0.0"
  }
}
```

```
.=====================================================.
|                    package.json                     |
|                                                     |
| * The manifest/metadata of your Node application.   |
| * Maintains ONLY your DIRECT dependencies.          |
|   (NPM automatically builds the massive, nested     |
|    dependency graph inside your node_modules folder)|
'====================================================='
                          |
                          v
.=====================================================.
|          Semantic Versioning (SemVer)               |
|                                                     |
|                  1  .  4  .  2                      |
|                  |     |     |                      |
|       [Major]----'     |     '----[Patch]           |
|   (Breaking changes)   |     (Bug fixes only)       |
|                        |                            |
|                     [Minor]                         |
|          (New features, backward safe)              |
'====================================================='
                          |
                          v
.=====================================================.
|          Version Ranges (Update Rules)              |
|                                                     |
|  ~ (Tilde)   : ~1.4.2 -> Locks Major & Minor.       |
|                Allows PATCH updates only (1.4.x).   |
|                (Downloads the latest bug fixes).    |
|                                                     |
|  ^ (Caret)   : ^1.4.2 -> Locks Major.               |
|                Allows MINOR & PATCH updates (1.x.x).|
|                (Downloads new features + bug fixes).|
|                                                     |
|  Exact       : 1.4.2 -> No prefix. Locks everything.|
|                Never updates automatically.         |
'====================================================='
```

Applications and packages also come with a **`package-lock.json`**:
* `package.json` is good to determine the direct dependencies but it **lacks consistency in packages that get downloaded**
	* If one machine downloads the packages and runs the Node app, it could run with dependencies differing slightly due to the semver naming convention. This could lead to non-deterministic results on different machines, especially CI environments where the app is tested and during CD where the app instances get deployed 
* `package-lock.json` fixes that:
	* It has no semver mentions for packages, only *exact package versions*
	* It lists ***all** the dependencies* i.e transitives too and not just the direct ones (Removes confusion)
	* Ensures *consistency* (always the same version is downloaded and executed between different machines)
* Both `package.json` and `package-lock.json` are *checked into version control* (Git)
	* When packages are updated to the latest and pushed, both these JSONs are updated so that another machine that downloads packages receives the latest but is also consistent, thanks to the `package-lock.json` file

```json
{
  "name": "my-application",
  "version": "1.0.0",
  "lockfileVersion": 3,
  "packages": {
    "": {
      "name": "my-application",
      "version": "1.0.0",
      "dependencies": {
        "express": "^4.18.2"
      }
    },
    "node_modules/express": {
      "version": "4.18.2",
      "resolved": "https://registry.npmjs.org/express/-/express-4.18.2.tgz",
      "integrity": "sha512-5T6peZAL...",
      "dependencies": {
        "array-flatten": "1.1.1"
      }
    },
    "node_modules/array-flatten": {
      "version": "1.1.1",
      "resolved": "https://registry.npmjs.org/array-flatten/-/array-flatten-1.1.1.tgz",
      "integrity": "sha512-PCVAQswW..."
    }
  }
}
```

```
[ Machine A (Developer) ]               [ Machine B (CI/CD) ]
               |                                      |
         npm install                            npm install
               |                                      |
               v                                      v
.-----------------------------.        .-----------------------------.
|        package.json         |        |        package.json         |
|   "express": "^4.18.2"      |        |   "express": "^4.18.2"      |
'-----------------------------'        '-----------------------------'
               |                                      |
               '-----( Without package-lock.json )----'
                     ( Non-Deterministic Build )
               |                                      |
        Gets v4.18.2                           Gets v4.19.0
        (App works fine)                       (App breaks in CI)
               
               
               |                                      |
               '-------( With package-lock.json )-----'
                       ( Deterministic Build )
                                  |
                                  v
.=====================================================================.
|                          package-lock.json                          |
|                                                                     |
|  * Checked into Git so both machines share it.                      |
|  * Bypasses the SemVer ranges in package.json completely.           |
|  * Locks direct dependencies to EXACT versions.                     |
|  * Locks all TRANSITIVE dependencies (dependencies of dependencies).|
'====================================================================='
                                  |
                                  v
              Both machines get exactly v4.18.2, guaranteed.
```

Where are the downloaded i.e installed packages located? In **`node_modules`**:
* Once we run `npm install`, based on the `package-lock.json` & `package.json` (or the version specified in the command), the package is installed into the **node_modules** folder at the root of the project
* **node_modules** is a **locale cache** of all our packages on that machine!
	* Since `package.json` & `package-lock.json` are sufficient to lock in the package version and other details for it, it is **not recommended (never do it)** to check node_modules into version control since **(1)** It can be consistently generated on the local machine and **(2)** These packages can be too heavy to store in Git and download
* A package must exist here for the app that loads it to run, else we get an error. It must be NPM installed

```
my-node-app/
 │
 ├── .git/                  <-- Version control tracking
 ├── .gitignore             <-- We add "node_modules" here so it is NEVER committed!
 │
 ├── package.json           <-- Defines your direct dependencies
 ├── package-lock.json      <-- Locks exact versions (This IS checked into Git)
 ├── server.js              <-- Your app code that requires/imports the packages
 │
 └── node_modules/          <-- The LOCAL CACHE generated by `npm install`
      │
      ├── express/          <-- Package must exist here for your app to run
      ├── lodash/           
      ├── array-flatten/    <-- Transitive dependencies live here too
      └── ...               <-- (This folder gets massive, which is why we ignore it in Git)
```

*   **Generation:** You do not create `node_modules` manually. It is automatically generated and populated the moment you run `npm install`
    
*   **Execution:** When `server.js` executes `require('express')`, Node looks directly inside the `node_modules` folder to find it. If it is missing, the app throws a module not found error

### Node process termination

When does Node terminate?
* When there is nothing to do

When is there nothing to do?
* When all these are true:
	* Call stack is empty (No synchronous execution pending)
	* All callbacks were executed, both Timer and I/O
	* All Promise callbacks were executed (All `process.nextTick` callbacks are handled)
	* **All connections are closed**

If a connection is *open*, that will not allow the Node application to terminate. Make sure to close your socket / db connections, etc!

```
.==================================================.
|             Node.js Termination Check            |
|         (Does the Event Loop have work?)         |
'=================================================='
                          |
           Are all of these conditions met?
                          |
  [ ] 1. Is the synchronous call stack empty?
  [ ] 2. Are all Timer and I/O callbacks executed?
  [ ] 3. Are all nextTick and Promise queues empty?
  [ ] 4. Are ALL connections/sockets CLOSED? 
         (Libuv calls these "Active Handles")
                          |
            .-------------+-------------.
           /                             \
     [ NO to any ]                  [ YES to all ]
           |                               |
           v                               v
 .-------------------.           .-------------------.
 |   Keep Running    |           |   Graceful Exit   |
 | (Event Loop spins)|           | (Node terminates) |
 '-------------------'           '-------------------'
```

```js
const net = require('net');

// 1. OPEN CONNECTION: We open a socket connection (an active handle).
// Because this connection is open, Node.js will NOT terminate.
const server = net.createServer();

server.listen(3000, () => {
    console.log("Server listening on port 3000. Node is kept alive.");

    // 2. CLOSING THE CONNECTION: 
    // We simulate closing the connection after 3 seconds.
    setTimeout(() => {
        console.log("Closing the server connection...");
        server.close(); // This removes the active handle.
        
        // At this exact moment, the call stack is empty, there are no timers left, 
        // no promises, and NO open connections. 
        // Therefore, Node.js automatically and gracefully terminates right here.
    }, 3000);
});
```



