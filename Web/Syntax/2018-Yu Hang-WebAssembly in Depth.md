# Chapter 1: A Brief History of WebAssembly.... 1

## 1.1 Evolution and Limitations of JavaScript.... 1

1.1.1 Rapid Growth and Benchmarks.... 1
1.1.2 The New Era of the Web and Ongoing Challenges.... 8
1.1.3 Insurmountable "Obstacles".... 11
1.1.4 Chrome V8 Engine Pipeline.... 17

## 1.2 Early Attempts — ASM.js and PNaCl. 28

1.2.1 The Forgotten ASM.js. 28
1.2.2 Legacy NaCl and PNaCl. 42

## 1.3 A New Possibility — WebAssembly.. 57

1.3.1 Change and Disruption.... 57
1.3.2 Moving Forward: WCG and WWG.. 85

# Chapter 2: Core Principles of WebAssembly (Based on the MVP Standard).... 90

## 2.1 Applications and Standard Web Interfaces.... 90

2.1.1 Compilation and Initialization.... 90
2.1.2 Module Validation.... 106
2.1.3 Error Handling.... 106
2.1.4 Memory Allocation.... 108
2.1.5 Tables.... 112

## 2.2 Deep Dive into the Design Model — Stack Machine.... 118

2.2.1 Stack-Based Virtual Machine.... 119
2.2.2 Reverse Polish Notation.... 125
2.2.3 Shunting-Yard Algorithm.... 126
2.2.4 Labels and Branches.... 130
2.2.5 Conditional Statements.... 135
2.2.6 Subroutine Calls.... 137
2.2.7 Variables.... 138
2.2.8 Stack Frames.... 139
2.2.9 Heap.... 140

## 2.3 Type Checking.... 141

2.3.1 Data Instruction Types.... 142
2.3.2 Basic Control Flow.... 144
2.3.3 Expression-Based Control Flow.... 149
2.3.4 Type Stack Consistency.... 151
2.3.5 Unreachable Code.... 155

## 2.4 Binary Encoding.... 156

2.4.1 Endianness — Big-Endian and Little-Endian.... 157
2.4.2 Integer Encoding Based on LEB128.... 161
2.4.3 Floating-Point Encoding Based on IEEE 754-2008.... 163
2.4.4 String Encoding Based on UTF-8.... 167
2.4.5 Module Data Types.... 168
2.4.6 Virtual Instructions and Encoding.... 169
2.4.7 Type Constructors.... 174

## 2.5 Modules.... 175

2.5.1 Sections.... 175
2.5.2 Index Spaces.... 185
2.5.3 Binary Prototype Structure.... 186

## 2.6 Memory Structure.... 196

2.6.1 Operators.... 197
2.6.2 Addressing.... 197
2.6.3 Alignment.... 198
2.6.4 Overflow and Resizing.... 203

# Chapter 3: Dynamic Linking and SIMD (Based on the MVP Standard).... 204

## 3.1 Dynamic Linking.... 204

3.1.1 ELF.. 206
3.1.2 Symbol Relocation.... 212
3.1.3 GOT (Global Offset Table).... 225
3.1.4 PLT (Procedure Linkage Table).... 229
3.1.5 Table-Based Dynamic Linking for Wasm Modules.... 233

## 3.2 Single Instruction, Multiple Data (SIMD).... 237

3.2.1 SIMD Applications.... 239
3.2.2 Parallelism and Concurrency.... 243
3.2.3 Flynn's Taxonomy.... 244
3.2.4 SIMD.js & TC39.. 246
3.2.5 SIMD Extensions in WebAssembly.... 248

# Chapter 4: Deep Dive into LLVM and WAT.. 250

## 4.1 LLVM — Low Level Virtual Machine.... 250

4.1.1 Traditional Compiler Architecture.... 251
4.1.2 LLVM Intermediate Representation (IR).... 252
4.1.3 LLVM-Based Compiler Architecture.... 254
4.1.4 LLVM Optimization Strategies.... 256
4.1.5 LLVM Command-Line Tools.... 261
4.1.6 WebAssembly and LLVM... 268

## 4.2 Defining a New Programming Language with LLVM.... 272

4.2.1 Turing Completeness and DSLs.. 276
4.2.2 Simple Lexer.... 280
4.2.3 RDP and OPP Algorithms.... 287
4.2.4 AST (Abstract Syntax Tree).... 295
4.2.5 Simple Parser.... 296
4.2.6 Generating LLVM-IR Code.... 303
4.2.7 Linking the Optimizer.... 307
4.2.8 Compiling to Object Code.... 308
4.2.9 Integrating the I/O Interaction Layer.... 312

## 4.3 WAT.. 315

4.3.1 S-Expressions.... 317
4.3.2 WAT/Wasm and Binary-AST.. 318
4.3.3 Other Topics and Design Principles.... 320

# Chapter 5: Fundamentals of Emscripten.... 322

## 5.1 A Powerful Tool — The Emscripten Toolchain.... 322

5.1.1 History of Emscripten.... 322
5.1.2 Architecture of Emscripten.... 324
5.1.3 Downloading, Installing, and Configuring Emscripten.... 326
5.1.4 Running the Test Suite.... 330
5.1.5 Compiling to ASM.js. 331

## 5.2 Bridging C/C++ and WebAssembly.. 333

5.2.1 Build Types.... 334
5.2.2 Emscripten Runtime Environment.... 342
5.2.3 Calling C/C++ Functions from JavaScript.... 351
5.2.4 Calling JavaScript Functions from C/C++.... 363

# Chapter 6: Language Bindings with Emscripten.... 382

## 6.1 Implementing Bindings with Embind.... 384

6.1.1 Simple Classes.... 389
6.1.2 Array and Object Types.... 391
6.1.3 Advanced Class Members.... 393
6.1.4 Overloaded Functions.... 407
6.1.5 Enum Types.... 408
6.1.6 Primitive Types.... 409
6.1.7 Container Types.... 411
6.1.8 Transpiling JavaScript Code.... 413
6.1.9 Memory Views.... 416

## 6.2 Implementing Bindings with WebIDL.... 417

6.2.1 Pointers, References, and Value Types.... 420
6.2.2 Class Member Variables.... 422
6.2.3 The "const" Keyword.... 423
6.2.4 Namespaces..... 424
6.2.5 Operator Overloading.... 425
6.2.6 Enum Types.... 426
6.2.7 Interface Classes.... 429
6.2.8 Raw Pointers, Null Pointers, and void Pointers.... 431
6.2.9 Default Type Conversions.... 434

# Chapter 7: Exploring Advanced Emscripten Features.... 437

## 7.1 Adding Optimization Workflows.... 437

7.1.1 Using Compiler Code Optimization Strategies.... 442
7.1.2 Minifying Code with Closure Compiler (GCC).... 444
7.1.3 Caching Module Objects with IndexedDB.... 446
7.1.4 Other Optimization Flags.... 453

## 7.2 Using the Standard Library and Filesystem.... 454

7.2.1 Using the Standard Library Based on musl and libc++.... 455
7.2.2 Virtual Filesystem Structure.... 458
7.2.3 Packaging Initialization Files.... 460
7.2.4 Basic Filesystem Operations.... 461
7.2.5 Lazy Loading.... 470
7.2.6 Fetch API. 474

## 7.3 Handling Browser Events.... 479

7.3.1 Event Registration Functions.... 480
7.3.2 Event Callback Functions.... 481
7.3.3 Common Types and Return Types.... 482
7.3.4 Frequently Used Events.... 484

## 7.4 Multimedia Processing with EGL, OpenGL, SDL, and OpenAL.... 487

7.4.1 Graphics Processing with EGL and OpenGL.... 488
7.4.2 Graphics Processing with SDL.... 494
7.4.3 Audio Processing with OpenAL.... 497

## 7.5 Debugging WebAssembly Applications.... 500

7.5.1 Compiler Debug Information.... 500
7.5.2 Using Debug Mode.... 502
7.5.3 Manual Tracing.... 503
7.5.4 Other Common Compiler Debug Options.... 505

# Chapter 8: WebAssembly Comprehensive Practice, Evolution, and Future.... 506

## 8.1 Comprehensive DIP Application.... 506

8.1.1 Application Description.... 506
8.1.2 Filters and Convolution.... 507
8.1.3 Core Component Types and Architecture.... 511
8.1.4 Writing the Basic Page Skeleton (HTML and CSS).... 512
8.1.5 Writing the Core Convolution Function (C++).... 513
8.1.6 Writing the Main Render Loop and "Glue" Code (JavaScript).... 515
8.1.7 Compiling and Running the Application with Emscripten.... 520
8.1.8 Performance Comparison.... 521

## 8.2 Common WebAssembly Toolchains.... 522

8.2.1 Cheerp.. 522
8.2.2 Webpack 4.. 524
8.2.3 WebAssembly Practice with Go and Rust.... 526
8.2.4 Binaryen.. 529
8.2.5 WasmFiddle. 530
8.2.6 Wabt. 531
8.2.7 AssemblyScript. 531

## 8.3 Future WebAssembly Proposals.... 531

8.3.1 GC (Garbage Collection).... 532
8.3.2 Multi-Threading and Atomic Operations.... 532
8.3.3 Exception Handling.... 532
8.3.4 Multi-Value Return Extensions.... 532
8.3.5 ES Modules.... 532
8.3.6 Tail Calls.... 533
8.3.7 Bidirectional BigInt Support.... 533
8.3.8 Custom Annotation Syntax.... 533
