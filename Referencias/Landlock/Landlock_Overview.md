# Landlock LSM Overview
Landlock is a Linux Security Module (LSM) that allows processes to sandbox themselves by restricting access to the filesystem.

## Key Concepts
- **Rules**: Definitions of allowed/denied file paths.
- **Ruleset**: A collection of rules applied to a process.
- **Inheritance**: Rulesets are inherited by child processes unless otherwise specified.

## CosmicOS Implementation
- **Primary Usage**: `clauncher` uses Landlock to ensure that applications can only write to their designated `~/.var/capps/<app>/` directory.
- **Enforcement**: Strictly enforced at the kernel level, preventing any escape even if the application is compromised.

## Reference
- [Linux Kernel Landlock Documentation](https://www.kernel.org/)
