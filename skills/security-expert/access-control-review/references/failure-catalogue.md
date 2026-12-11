# Access control failure catalogue

Work through each class and record a verdict. Most real compromises are opportunistic exploitation of bugs in complex, widely used products — so assume the boring classes are present until shown absent.

## Memory safety

**Stack smashing.** A program accepts an argument of any length into a fixed buffer; the trailing bytes overwrite the stack and are executed. The classic exploit arranges a landing pad of no-operation instructions to catch the processor and deliver it to the attack code, which typically opens a shell with administrative privilege. Violations of memory safety accounted for well over half of operating-system exploits in the late 1990s and early 2000s; the proportion has been falling slowly since.

**Use after free.** Now the most common cause of remote execution vulnerabilities, and a major source of browser attacks. Memory is freed and then still used — often because of confusion over which part of the program owns the free. If a malicious allocation takes its place on the heap, an innocuous old function call invokes a malicious one instead.

**Variants.** Improper string termination, an undersized buffer passed to a path-manipulation function, and many subtler errors. Stack-overwriting attacks have been found against smartcards and hardware security modules, whose designers really should have known better.

## Input sanitisation

The general theme is data in grammar A being interpreted as code in grammar B. A stack overflow is a type-safety failure; SQL injection is a sanitisation failure; both start with untrusted input.

Injection is the commonest attack based on failure to sanitise. Error messages often give the game away, letting a capable user infer enough to mount the attack. The usual remedy — treat all user input as suspicious and validate it — is harder than it looks: it is difficult to anticipate every attack, and a filter written for one shell may not know about extensions present in another.

**Prefer designing the attack out** — act on user input only in a safe context, such as parameterised queries — over blacklisting specific exploits, which needs competent ongoing maintenance.

## Race conditions

A transaction in two or more stages, where access rights are verified at one stage and something sensitive happens at another. If state can be altered between them, there is an attack.

The classic Unix example is `mkdir`: allocate storage, then transfer ownership. Because the steps were separate, a user could start `mkdir` in the background, suspend it after the first step, replace the new directory with a link to the password file, and let the original process resume and change ownership of the password file to them.

A modern version hits container system-call wrappers. These run in kernel address space, parse and modify system calls, and encapsulate only security logic. They generally assume system calls are atomic — but kernels are highly concurrent, and two system calls can race for shared memory. That gives time-of-check-to-time-of-use attacks. One early example calls a path whose name spills over a page boundary by one byte, causing the kernel to sleep while the page is fetched, then replaces the path in memory. As core counts rise and containers become the default deployment, this class grows.

**Backup and recovery** is a separate timing problem. Letting users recover their own files is convenient, but revoked access rights can be reacquired, and more subtle tricks are possible.

## Control-flow attacks

Data execution prevention marks memory as either code or data, so unauthorised code should not run. Return-oriented programming defeats it: find gadgets — instruction sequences with a useful effect ending in a return — and chain enough of them into a Turing-powerful machine. It evolved from return-to-libc, which borrows gadgets from the shared C library.

Block-oriented programming can often generate attacks automatically from crashes found by fuzzing, defeating current control-flow-integrity controls. The coevolution of attack and defence continues.

## Microarchitectural side channels

Modern CPU pipelines are long and complex enough that they speculate ahead, executing instructions the current process would not be allowed to execute. The path not taken still loads information into a cache, and the resulting timing delays leak it. With cunning, one process can read another's memory.

Meltdown exploits out-of-order execution; Spectre exploits speculative execution. Mitigations exist, further attacks of the same family keep appearing, and it may take a new generation of processors to bring them under control. These attacks limit what containers, virtual machines and enclaves can promise — they may stop careful firms from entrusting high-value keys to enclaves at all.

## User interface failures

The commonest way to attack a fortress is to trick the guards into helping you.

**Trojan horse.** A program the administrator is invited to run. Early versions were games that checked whether the player was the administrator and, if so, created another administrator account with a known password. A variant gives a program the same name as a common utility, abuses the administrator privilege, then invokes the genuine utility — then complains to the administrator that something is wrong with the directory.

**Confused deputy.** If A does a task on behalf of B, and A's authority comes from both, and A's authority exceeds B's, things go wrong. The Unix fix was to stop the administrator's `PATH` containing `.`. It is a small detail, and access control requires getting many such details right, and they are not obvious in advance.

**Confirmation fatigue.** This may be the most serious UI failure by number of systems attacked. Two facts combined: an operating system forever popping up confirmation dialogues, which trained people to click boxes away to get work done; and a requirement to be an administrator to install anything. Since ordinary people need to install software to work, hundreds of millions had administrator privileges they should not have needed, and installed malicious code when a website simply told them to. Compounded by application developers insisting their code run as root. The same pattern is taking root on mobile, as businesses push people to install apps that demand access to data and services they should not have.

## Remedies, and their limits

1. **Specific defences.** Stack canaries, data execution prevention, address-space layout randomisation, control-flow integrity. Each was a real improvement and each has been partially bypassed. ASLR matters more now that ROP toolkits exist. CFI analysis is not precise, and block-oriented programming exploits the gaps.
2. **Better tools.** Static analysis finds large numbers of potential bugs if used from the start of a project; added later it produces thousands of alerts that are a pain to deal with. The radical fix is a better language — memory-safe systems languages rather than C or C++.
3. **Training.** Every programmer trained to write secure code. It works, and it is not sufficient on its own.
4. **DevSecOps.** Agile development extended to allow very rapid patch deployment and incident response, so design, coding and testing effort can be aimed at the most urgent problems.

Architecture matters most. Clean interfaces that evolve in a controlled way, under the eye of someone experienced with a long-term stake in the product's security, makes a large difference. Programs should hold only as much privilege as they need, and the default configuration — in general the easiest way of doing something — should be the safe way.

## Environmental creep

Many security failures result when environmental change undermines a security model. Mechanisms that worked adequately in an initial environment often fail in a wider one, and access control is no exception.

Unix was designed as a single-user system, then became an operating system for skilled, trustworthy people in a laboratory sharing one machine, where the mechanism's job was to contain mistakes. The Berkeley versions assumed an extension from one machine to a LAN under one management. The Internet protocols — telnet, ftp, DNS, SMTP — were written for mainframes on a secure network, where the network was outside the security protocols and no authorisation was transferred. Sun's NFS assumed a single firm with multiple trusted LANs. Kerberos, TLS and SSH were retrofitted as duct tape.

The result is a world where some original assumptions apply partially and none apply globally. Users are no longer trustworthy-but-occasionally-incompetent; they are largely unskilled, and some are both capable and hostile. Code used to be simply buggy; now there is a lot of malicious code. Attacks on communications used to be the purview of intelligence agencies; now youngsters download attack tools and launch them without understanding how they work.

**Review question:** list the assumptions the model makes about who operates the machine, who writes the code and who the users are. For each, ask whether it still holds — and whether the answer changed gradually enough that nobody noticed.
