# Landlock LSM Overview
Landlock is a Linux Security Module (LSM) that allows processes to sandbox themselves by restricting access to the filesystem.

## Technical Overview
Landlock is a stackable Linux Security Module (LSM) designed to mitigate the security impact of bugs or malicious behaviors by allowing processes to restrict their own ambient rights.

### Core Objectives
- **Sandbox Isolation:** Empowers processes to securely restrict themselves to specific resources.
- **Stackable LSM:** Can be used in addition to existing system-wide access controls (e.g., SELinux, AppArmor).

### Restricted Resources
Landlock restricts a process's access to three primary categories:
1. **Data:** Filesystem paths, sockets, and pipes.
2. **Other Processes:** Signals and `ptrace` operations.
3. **Kernel-Internal Resources:** Capabilities and namespace types (restricting the ability to create or join new namespaces).


## CosmicOS Implementation
- **Primary Usage**: `clauncher` uses Landlock to ensure that applications can only write to their designated `~/.var/capps/<app>/` directory.
- **Enforcement**: Strictly enforced at the kernel level, preventing any escape even if the application is compromised.

## Reference
- [Linux Kernel Landlock Documentation](https://www.kernel.org/)
