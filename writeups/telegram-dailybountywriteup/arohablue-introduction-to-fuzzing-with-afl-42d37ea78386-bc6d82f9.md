# Fuzzing with AFL++

- **Source URL:** https://medium.com/@arohablue/introduction-to-fuzzing-with-afl-42d37ea78386?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20241227005206/https://medium.com/@arohablue/introduction-to-fuzzing-with-afl-42d37ea78386
- **Fetched:** 2026-12-23
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8298 (id 8298)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Fuzzing with AFL++

# **Introduction**

Fuzzing is an essential technique in software security that involves feeding unexpected or random inputs to a program to uncover hidden bugs, vulnerabilities, and crashes. I got interested in fuzzing while working on a project to develop an Agent Computer Interface (ACI) for penetration testing. One of the toolsets I want the agent to have is fuzzing tools. So I started learning more about fuzzing and if we can leverage LLM’s to do it for us.

In this blog, we start with a gentle introduction to fuzzing and we will demonstrate a simple buffer overflow vulnerability in C and use AFL++ to fuzz the program. This blog will give a basic hands-on experience on how fuzzing works.

In future, blogs we will delve more into oss-fuzz and oss-fuzz-gen which used LLM to generate fuzzing harnesses automatically. The idea is to provide LLM’s with the necessary context and tools to work on fuzzing.

# Setting Up AFL++

## Install AFL++

You can install it using your package manager or by cloning its GitHub repository:

```
sudo apt install afl++  # For Debian-based systems
# OR
# Clone and build from source
git clone https://github.com/AFLplusplus/AFLplusplus.git
cd AFLplusplus
make
sudo make install
```
## Prepare the Target Program

First, we need a program to fuzz. We will take a simple example in which is vulnerable to a **buffer overflow** it uses `strcpy` to copy a user-provided string into a fixed-size buffer (`char buffer[20]`) without checking the input length. If the input exceeds 20 characters, it overwrites adjacent memory causing a crash.

**Example**: Supplying input over 20 characters (e.g., `./program AAAAAAAAAAAAAAAAAAAAA`) will lead to a segmentation fault.

```
#include <stdio.h>
#include <string.h>
int main(int argc, char *argv[]) {
    // Define a buffer of size 20
    char buffer[20];
    // Check if command line arguments are passed
    if (argc < 2) {
        printf("Usage: %s <string>\n", argv[0]);
        return 1;
    }
    strcpy(buffer, argv[1]);  // Vulnerable to buffer overflow
    // Display string
    printf("You entered: %s\n", buffer);
    return 0;
}
```
Save this file as `target.c`.

## Instrument the Program

AFL++ uses instrumentation to monitor the code on how it behaves under different inputs. To instrument the program, we will compile it with AFL++’s provided `afl-cc`

`afl-cc -o target target.c`
This will generate an executable file named `target` in the same directory.

# Running AFL++

## Create Input Corpus

AFL++ requires an initial set of inputs (seed corpus) to start fuzzing. we will Create a directory name input and populate it with a test case file:

```
mkdir input
echo "AAAAAAAAAAAAAAAA" > input/testcase
```
## Start Fuzzing

Run AFL++ with the instrumented binary and the input corpus:

`afl-fuzz -i input -o findings -- ./target @@`
- `-i inputs`: Input directory containing seed files.
- `-o findings`: Output directory where AFL++ will store crash reports and logs.
- `./target @@`: Instructs AFL++ to pass the fuzzed input file as an argument to the target program.

## Monitor Progress

AFL++’s terminal interface provides real-time statistics about the fuzzing process, such as execution speed, unique crashes, and code coverage. \

AFL uses a genetic algorithm to intelligently **mutate input data**, it’s aim is to discover new **code paths** and uncover potential vulnerabilities by feeding the program **increasingly complex inputs** based on the coverage information gathered. It’s good to write a fuzzer that maximize the code coverage.

Depending on CPU usage, power, and other factors it can take a while for AFL to find this crash.

# Analyzing Results

AFL++ begins by mutating input values and testing various combinations. Eventually, AFL will generate inputs that trigger a **buffer overflow**. For example the below input:

`AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA`
This input exceeds the bounds of the buffer, causing the program to crash with a segmentation fault error:

`zsh: segmentation fault  ./target "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA"`
# Debug the Issue

If AFL++ discovers a crash, it will save the input that caused the crash in the `findings/crashes` directory. You can use these files to reproduce and analyze the issue:

`./target < findings/crashes/id:000000,sig:11,src:000000,op:flip1,pos:0`
Use debugging tools like `gdb` to analyze the crash:

```
gdb ./target
run < findings/crashes/id:000000,sig:11,src:000000,op:flip1,pos:0
```
You’ll see that the program crashes at the line *strcpy(buffer, argv\[1\])* confirming the vulnerability.

# Conclusion

This simple example demonstrates how to use AFL++ to fuzz a target program. While this example is basic, the same principles apply to larger, more complex programs. With this initial knowledge of what fuzzing is, we will look more into how Google is doing continuous fuzzing at scale with open-source projects at [*oss-fuzz*](https://github.com/google/oss-fuzz).

Happy fuzzing!
