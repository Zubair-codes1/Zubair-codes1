# Hey, I’m Zubair 👋

**Computer Science at King’s College London**

I build compilers, UNIX tools and software for the centre where I tutor.

[**Portfolio ↗**](https://zubairdevfolio.netlify.app/) · [**LinkedIn ↗**](https://www.linkedin.com/in/cs-with-zubair/) · [**Email me ↗**](mailto:zubairabdulmatin@gmail.com)

## One expression, three projects

```cpp
def void main() {
    print(2 + 3 * 4);
}
```

I wrote this in **Z++**, a language I designed. I ran it on my virtual machine, piped the output through my shell, then encoded the answer as a chat message.

### 🟣 [ZVM](https://github.com/Zubair-codes1/ZVM-Zubair_Virtual_Machine) · A compiler and a VM

`Java` `Compiler design` `Bytecode`

I chose a stack machine to keep the compiler simple. Each arithmetic instruction takes its inputs from the stack and pushes one result back. That meant I could generate code without writing a register allocator.

My parser groups `3 * 4` together before the addition. The code generator walks that syntax tree and emits `MULT` before `ADD`. Here’s what I saw in the debugger, with the top of the stack on the left.

| Step | Stack | Result |
| --- | --- | --- |
| `PUSH` × 3 | `4 3 2` | Inputs ready |
| `MULT` | `12 2` | 3 × 4 = 12 |
| `ADD` | `14` | 2 + 12 = 14 |
| `PRINT` | Empty | Prints **14** |

#### 🔬 Inside the 123-byte binary

I wrote the lexer, parser and semantic analyser in Java. Once the compiler has checked the program and generated assembly, my two-pass assembler resolves labels such as `:main` and writes a binary file. This example has a **15-byte header**, an empty constant pool and **9 instructions × 12 bytes**. The three extra instructions handle the call to `main`, the return and the halt.

```asm
    CALL :main
    HALT
:main
    PUSH 2
    PUSH 3
    PUSH 4
    MULT
    ADD
    PRINT
    RET
```

I kept the instruction records a fixed size. Even `ADD` reserves space for an operand it never uses, but the VM can find any instruction by its index. Each record also carries its assembly line number, which I use in the debugger and stack traces.

For function calls, I gave each invocation its own local variables and return address. That lets a recursive call reuse the same code without overwriting the caller’s locals.

[Binary writer](https://github.com/Zubair-codes1/ZVM-Zubair_Virtual_Machine/blob/main/assembler/src/BinaryWriter.java) · [Call frames](https://github.com/Zubair-codes1/ZVM-Zubair_Virtual_Machine/blob/main/vm/src/Frame.java) · [VM execution loop](https://github.com/Zubair-codes1/ZVM-Zubair_Virtual_Machine/blob/main/vm/src/VirtualMachine.java)

[**Z++ language guide ↗**](https://github.com/Zubair-codes1/ZVM-Zubair_Virtual_Machine/blob/main/docs/Z%2B%2B.md) · [Instruction set](https://github.com/Zubair-codes1/ZVM-Zubair_Virtual_Machine/blob/main/docs/ISA.md) · [Example program](https://github.com/Zubair-codes1/ZVM-Zubair_Virtual_Machine/blob/main/programs/compilerTest.zpp)

### 🔵 [Zerminal](https://github.com/Zubair-codes1/Zerminal) · From shell to pixels

`C` `POSIX` `Raylib`

I wrote a UNIX shell and a graphical terminal to run it in. Here’s my shell filtering the output of the compiled Z++ program.

> **Input** `java -jar vm.jar demo.bin | grep OUTPUT`
>
> **Output** `VM OUTPUT: 14`

**Inside the shell**, my code forks two processes and uses `dup2()` to connect Java’s output to the input of `grep`. The subtle part is closing the unused pipe ends. If the shell keeps a write end open, `grep` can wait forever for more input.

**Inside the window**, a reader thread interprets ANSI escape sequences from the pseudo-terminal. That leaves the main thread free to handle keystrokes and draw characters from an 8×16 bitmap font, even while the shell waits for a command to finish.

[**Shell source ↗**](https://github.com/Zubair-codes1/Zerminal/blob/main/src/shell.c) · [Window and PTY](https://github.com/Zubair-codes1/Zerminal/blob/main/src/manager.c) · [Shell tests](https://github.com/Zubair-codes1/Zerminal/blob/main/tests/test_shell.c)

### 🟢 [ZMP](https://github.com/Zubair-codes1/ZMP-Zubair_Messaging_Protocol) · A chat protocol over TCP

`C` `Sockets` `I/O multiplexing`

TCP gives me a stream of bytes. I designed a five-byte header so a receiver can tell what kind of message is coming and how much data to expect. Here’s the **seven-byte packet** my encoder produced for the text `14` on my Mac.

| Field | Hex | Meaning |
| --- | --- | --- |
| 🟪 Type | `02` | Chat message |
| 🟦 Checksum | `69 AC` | Fletcher-16 |
| 🟨 Length | `02 00` | 2 bytes |
| 🟩 Payload | `31 34` | ASCII “14” |

I used `select()` to handle multiple clients in one server loop. One integration test starts a server and two real client processes. One creates a room and the other joins. The test writes a message to the first client’s standard input, then checks the second client’s output for the sender’s name and message.

[**Protocol design ↗**](https://github.com/Zubair-codes1/ZMP-Zubair_Messaging_Protocol/blob/main/docs/protocol.md) · [Packet encoder](https://github.com/Zubair-codes1/ZMP-Zubair_Messaging_Protocol/blob/main/src/protocol.c) · [Integration tests](https://github.com/Zubair-codes1/ZMP-Zubair_Messaging_Protocol/blob/main/tests/integration_tests.c)

## 🟠 Tuition centre portal

`Django` `React` `PostgreSQL` `Docker` `DigitalOcean`

I built and deployed a reporting portal for the London learning centre where I tutor. Tutors write feedback after lessons, admins review it, and families receive the approved reports by email.

> **How do you let someone review reports without letting them approve their own?**

Some of us teach and handle admin work. I built separate workspaces that staff can switch between. The server checks who wrote the report, so switching roles still leaves approval to a colleague.

- **Updating a lesson** · I integrated the Teachworks API so an admin can preview a single timetable change. When they confirm, the portal fetches the data again and checks that it still matches what they reviewed.
- **Sending a report** · The portal rechecks the recipient and report version before sending through the Gmail API. If Gmail doesn’t return a message ID, I flag the attempt for staff to check. An automatic retry could send a family the same report twice.

I also set up separate staging and production deployments on DigitalOcean. Staging uses fictional records and simulates email delivery, so I can test the full review workflow without contacting families.

### 📊 Load testing with 30 staff sessions

I seeded a local PostgreSQL database with 500 fictional students and 1,500 reports. Tutors opened assignments, submitted feedback and reloaded their work while admins searched for students and filtered the review queue.

| Sessions | Median | 95th percentile |
| ---: | ---: | ---: |
| 10 | 102 ms | 220 ms |
| 20 | 199 ms | 439 ms |
| 30 | 279 ms | 668 ms |

All **720 requests** returned the expected HTTP status. To check that feedback actually survived the write, I gave every submission a unique marker. I found **all 162 markers** on the reloaded pages and in PostgreSQL.

This was a local burst test with one Gunicorn worker. It excludes internet latency and browser rendering.

## 🟡 More projects

### 🎱 [PhysicsEngine2D](https://github.com/Zubair-codes1/PhysicsEngine2D) · C++ and SFML

When a frame takes twice as long to draw, a falling ball should still accelerate at the same rate. I separated the [physics loop](https://github.com/Zubair-codes1/PhysicsEngine2D/blob/main/src/World.cpp) from rendering. The simulation advances in fixed steps of **1/60 second** and carries leftover time into the next frame. I capped each update at five steps so one slow frame can’t trap the renderer in a long catch-up loop.

### 🏠 Property data pipeline · Python

I automated recurring Excel reports for an estate agency. I wrote the API integration, cleaned and filtered listings, and added scheduling and caching so repeat runs could reuse previously fetched data.

### 🤝 Student grouping tool · Django

My university team built a tool for allocating students to project groups. I worked on the data model, validation and tests, then built views for exploring an allocation run and seeing which students ended up together.

## 🌱 Currently building ZOS

After designing a virtual CPU, I’m learning to boot a kernel and handle I/O in C and NASM.

[**Get in touch ↗**](mailto:zubairabdulmatin@gmail.com)
