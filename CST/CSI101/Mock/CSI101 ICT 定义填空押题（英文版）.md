---
title: CSI101 ICT 定义填空押题（英文版）
tags: [CSI101, mock, ICT, 填空, 押题, 含答案]
course: CSI101 Computer Systems
---

# CSI101 ICT 定义填空押题（英文版·含答案）
# Concept Gap-Filling Prediction Paper (English, with Answers)

> **模拟对象**：In-Class Test（30%，Week 10 Friday 19:00–20:00，范围 Week 1–9）
> **题型**：Gap filling 概念填空——全部为**定义/术语/数值**填空，按课件原词出题（本卷为英文版，与实际试卷语言一致）
> **题量**：52 题（约 80 空），覆盖 W1–W9 高频考点
> **使用方式**：**答案已加粗填在空格处**，可直接背诵式复习；想自测时用手遮住粗体部分作答
> **与其它模拟卷的关系**：[[CSI101 ICT 模拟卷（填空版）]]（含汇编指令序列表格填空）＋ [[CSI101 ICT 完整模拟卷（W1-W9）]]（MCQ 全真）＋ 本卷（纯概念定义）＝ 三卷合练全覆盖

---

## 🔮 押题说明（考点预测）

按课件"Assessment 题型 = MCQ + gap filling + Assembly Programming"的设定，gap filling 部分最可能考**定义型概念**，出现概率最高的是：

1. **W1 冯·诺依曼模型**（shared memory、bottleneck）与三大组成；
2. **W2 FDE 循环**（PC→MAR→MDR→CIR 寄存器链）与 CPU 五组件；
3. **W5 三种翻译器 + 链接器**（compiler/interpreter/assembler/linker）；
4. **W6 补码与 IEEE 754**（negate 规则、overflow 判定、excess-127、特殊值）；
5. **W8 SRAM vs DRAM**（capacitor/flip-flop、refresh、volatile）与 endian；
6. **W9 Cache**（locality、Y = X mod N、替换/写策略）与**磁盘访问时间、虚拟内存**。

---

## Part A · W1 Introduction to Computer Systems

**A1.** A computer system consists of three components working together: **hardware**, **software** and **data**. Remove any one of them and there is no system — only parts.

**A2.** In the von Neumann model, **programs** and **data** are stored in the **same** memory, and both travel between the **CPU** and **memory** over the **same** path — this competition is called the **von Neumann bottleneck**.

**A3.** The von Neumann bottleneck can be eased by using **cache**, wider buses and prefetching.

**A4.** In the **Harvard** architecture, instructions and data are kept in physically separate memories with separate buses, so instruction fetching and data access can happen at the same time.

**A5.** Machine instructions that change the order of execution, such as JMP, JC, CALL and RET, belong to the **program control transfer** category.

## Part B · W2 Processors

**B1.** The five key components of a CPU are: the **control unit**, the **ALU**, the **clock**, **buses** and **registers**. Among them, only the **registers** store anything.

**B2.** In the fetch step, the address held in the **PC** is copied into the **MAR**; the instruction fetched from memory passes through the **MDR** and is copied into the **CIR** register; finally the **PC** is incremented to point to the next instruction.

**B3.** During decode, the control unit splits the instruction into the **opcode** (what operation to do) and the **operand** (what to operate on).

**B4.** The component that understands instructions and tells all other components what to do is the **control unit**; the component that performs arithmetic and logic operations is the **ALU**.

**B5.** The address bus is **uni**-directional, while the data bus is **bi**-directional.

**B6.** A 32-bit address bus can address **2³² (4,294,967,296)** memory locations, i.e. about **4** GB.

**B7.** The x86 (Intel/AMD) architecture is an example of **CISC**, while ARM is an example of **RISC**.

**B8.** A 3 GHz clock means **3 × 10⁹ (3 billion)** clock cycles per second.

## Part C · W3–W4 Assembly Programming

**C1.** The LOOP instruction always uses register **ECX** as its counter, and each iteration **decrements** it by 1.

**C2.** The flag that is set when an unsigned result does not fit in the available bits is **CF**; the flag that indicates a signed result is wrong is **OF**; the flag that is set when the result is zero is **ZF**.

**C3.** Before a signed division (IDIV), the instruction **CDQ** must be used to sign-extend EAX into EDX.

**C4.** To divide a negative number by 2 with a right shift, **SAR** must be used instead of SHR, because it **copies** the sign bit.

**C5.** The instruction that loads the *address* of a variable (rather than its value) into a register is **LEA**.

**C6.** After calling a __cdecl function with two int arguments, the caller cleans the stack with the instruction **add esp, 8**.

**C7.** Inside a function, registers such as ESI/EDI/EBX must be saved with **push** at the beginning and restored with **pop** at the end.

**C8.** The instruction `xor eax, eax` sets EAX to **0** — it is the fastest way to clear a register.

## Part D · W5 High-Level Languages, Compilers & Linking

**D1.** A **compiler** translates the whole program into machine code *before* execution; an **interpreter** translates and executes one statement at a time; an **assembler** translates assembly instructions into binary codes.

**D2.** A compiler can translate a module into binary code, but it cannot resolve references to other modules — that job is done by the **linker**, which joins all the binary parts together into one executable file.

**D3.** Java source code is first compiled into **byte codes**, which is then executed by the **JVM (Java interpreter)** — an interpreter that is also called a virtual machine.

**D4.** In a programming language, the words and punctuation are collectively called **tokens**; the set of rules for combining them into valid statements is the **grammar** (syntax); the rules for interpreting the meaning of a valid statement are its **semantics**.

**D5.** A step-by-step method that solves a well-formulated problem is called an **algorithm**; it is **language**-independent (it can be written in English or pseudocode), whereas a program is language-**dependent**.

**D6.** Compiled code executes much **faster** than interpreted code, but interpreters are better for **rapid prototyping** (quickly testing frequently modified programs) and give a uniform execution environment across different computers.

## Part E · W6 Binary Arithmetic & Floating Point ⭐

**E1.** In BCD, each decimal digit is converted to binary using **4** bits per digit, so one byte can store unsigned decimal numbers from **0** to **99**.

**E2.** The last **4** bits of an ASCII digit character are exactly its BCD representation (e.g. ASCII '5' = 0110101, BCD = 0101).

**E3.** In sign-and-magnitude representation, the MSB is the **sign** bit (0 = +, 1 = −); this scheme has **two** zeros (+0 and −0) and its addition requires both an adder and a **subtracter**.

**E4.** In one's complement, a negative number −N is represented as the **complement (invert all bits)** of +N; when addition produces a carry-out on the left, it must be wrapped around and added back — this is called the **end-around** carry.

**E5.** To negate a two's complement number: **invert** all the bits, then **add** 1.

**E6.** Two's complement has **one** zero, and addition needs only an **adder** with no end-around carry.

**E7.** Sign extension of a two's complement number: simply **replicate** the sign bit (add 0s on the left for positive, 1s for negative).

**E8.** Overflow occurs only when the two operands have the **same** sign and the result has the **opposite** sign; adding a positive to a negative **can never** overflow.

**E9.** In IEEE 754 single precision, the 32 bits are arranged as: **1** bit of sign, **8** bits of exponent and **23** bits of fraction.

**E10.** The single-precision exponent is stored with an excess of **127**: true exponent = stored value − 127. The stored values 00000000 and 11111111 are **reserved**.

**E11.** After normalisation, in base 2 there is always a **1** to the left of the binary point, so that digit is not stored — it is called the **hidden** bit.

**E12.** In IEEE 754: exponent = all 1s and fraction = all 0s represents **±infinity** (the sign bit decides + or −); exponent = all 1s and fraction ≠ 0 represents **NaN**, produced by invalid results such as √(−1) or ∞/∞.

**E13.** The 32-bit float covers about 1.2 × 10⁻³⁸ to 3.4 × 10³⁸, but **not every** number in the range can be represented — the gaps get larger as the **exponent** grows.

**E14.** The double-precision format uses **1** bit sign, **11** bits exponent (excess-**1023**) and **52** bits fraction.

## Part F · W8 RAM & Memory Hierarchy

**F1.** Memory is **byte**-addressable: one memory address refers to **8** bits of data.

**F2.** On a little-endian machine, the **least** significant byte is stored at the lowest address; the x86 architecture is **little**-endian.

**F3.** DRAM stores each bit as charge in a microscopic **capacitor** and therefore must be **refreshed** (typically every 64 ms); SRAM stores each bit in a **6**-transistor flip-flop circuit and needs no refresh.

**F4.** Both DRAM and SRAM are **volatile** memory: they lose their contents when the power is turned off.

**F5.** ROM is **non-volatile**; data that can be erased electrically uses **EEPROM**; Flash memory is technically a special type of **EEPROM**.

**F6.** 1 KB = **1024** bytes; 1 MB = **1024** KB = **1,048,576 (2²⁰)** bytes.

**F7.** Going down the memory hierarchy (register → cache → RAM → disk): capacity **increases**, access time **increases**, and cost per bit **decreases**.

**F8.** The two key memory metrics are **latency** (time to the first data word, in ns) and **bandwidth** (data volume per second, in GB/s).

**F9.** A CPU with a 16-bit address width can access at most **64** KB of memory.

## Part G · W9 Cache, Disk & Virtual Memory ⭐

**G1.** Cache is much smaller than main memory but much faster; it is accessed by **content** rather than by address, so it is often called **content addressable** memory.

**G2.** "Data that was recently used is likely to be used again soon" is **temporal** locality; "data near a recently used address tends to be accessed together" is **spatial** locality.

**G3.** In a direct-mapped cache with N blocks, main-memory block X maps to cache block Y = **X mod N**. (With 10 blocks, block 27 maps to block **7**.)

**G4.** Inside each cache block, the **tag** field distinguishes one cached memory block from another, the **valid** bit indicates whether the block is in use, and the **offset** field points to the desired data within the block.

**G5.** The replacement policy that evicts the block **unused for the longest time** is **LRU**; the one that evicts the block that has **been in the cache the longest** is **FIFO**; the policy that looks into the future to see which block will not be needed for the longest time is **optimal** (only used as a benchmark).

**G6.** The write policy that updates the cache **and** main memory simultaneously on every write is **write through**; the policy that delays the update until the **dirty** block is replaced is **write back**.

**G7.** A cache that stores both instructions and data is a **unified (integrated)** cache; systems with separate instruction and data caches use a **Harvard** cache.

**G8.** The smallest unit that can be read from or written to a disk is a **sector**; CHS addressing stands for **cylinder**, **head** and **sector**; addressing by the absolute number of a sector is called **LBA**.

**G9.** Reading data from a disk involves: positioning the arm over the proper track (**seeking**), waiting for the desired sector to rotate under the head (**rotational latency**), and then moving the bits under the head (**transfer**).

**G10.** Average disk access time = queue + **seek** + **rotational latency** + **transfer** + overhead. For a 7200 RPM disk, the average rotational latency is about **4.17** ms (8.33 ms per revolution ÷ 2).

**G11.** Virtual memory is, in a sense, the opposite of caching: it uses the **hard disk** (low-level memory) to "expand" the **main memory** (high-level memory); the disk area reserved for this purpose is called the **swap area**.

**G12.** When the processor needs more RAM space, unused data is **swapped** out to the designated disk space; this improves flexibility but is **slower** than RAM.

---

## 复习提示 Hints

- 加粗部分就是答案，**遮住粗体自测**后再翻开对照；
- W6/W9（Part E/G）分值密度最高，优先反复背；
- 计算型空位（B6、B8、F6、F9、G3、G10）建议**手算一遍**再背数值；
- 需要无答案版自测时告诉我，我可以另存一份纯题版。

---

## 📚 相关笔记 Related

- 概念速查：[[CSI101/Note/ICT 知识点梳理|ICT 知识点梳理]]
- 逐周复习：[[CSI101/Note/期末复习/00 期末复习总览|00 期末复习总览]]
- 姊妹卷：[[CSI101 ICT 模拟卷（填空版）]] ｜ [[CSI101 ICT 完整模拟卷（W1-W9)]]
