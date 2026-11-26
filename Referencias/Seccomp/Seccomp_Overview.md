# Seccomp-BPF Overview
Seccomp (Secure Computing Mode) is a kernel feature that filters system calls made by a process.

## Key Concepts
- **Filter**: A BPF (Berkeley Packet Filter) program that evaluates syscalls.
- **Action**: The kernel's response to a syscall (ALLOW, KILL, ERRNO, TRAP).
- **Architecture**: CosmicOS uses Seccomp-BPF to restrict the syscall surface based on the `AppClass` defined in the manifest.

## CosmicOS Implementation
- **clauncher**: Dynamically applies seccomp profiles during the execve phase.
- **Default Policy**: Most applications are restricted to a "minimalist" syscall set to reduce the attack surface.

## Reference
- [Linux Kernel Seccomp Documentation](https://www.kernel.org/)
