\# Module 1: Computer Fundamentals (Notes \& Lab)



\*\*Scope:\*\* Personal Windows 11 laptop (Authorised learning lab only).  

\*\*Goal:\*\* Build a security-ready foundation of hardware, OS internals, permissions, and Windows defender tools.



\---



\## Part 1: Core Concepts Learned



\### 1. Computer Architecture

\- \*\*CPU:\*\* Executes program instructions (the brain).

\- \*\*RAM:\*\* Temporary working memory for currently running programs (cleared on reboot).

\- \*\*Storage (SSD/HDD):\*\* Permanent storage for OS, programs, and files.

\- \*\*Operating System (OS):\*\* Manages hardware, memory, processes, and user permissions.

\- \*\*Security takeaway:\*\* Malware sitting on disk is inactive; it becomes dangerous when loaded into \*\*RAM\*\* and executed by the \*\*CPU\*\*.



\### 2. Hardware, Software \& Firmware

\- \*\*Hardware:\*\* Physical components (CPU, RAM, disk, network card).

\- \*\*Software:\*\* Applications and OS instructions.

\- \*\*Firmware (BIOS/UEFI):\*\* Low-level software on the motherboard that runs \*\*before\*\* the OS boots.

\- \*\*Security takeaway:\*\* \*\*Secure Boot\*\* in UEFI ensures only a trusted OS loads at startup.



\### 3. Program vs Process vs Service

\- \*\*Program:\*\* A file stored on disk (e.g., `chrome.exe`).

\- \*\*Process:\*\* A running instance of a program loaded into RAM with a unique \*\*PID (Process ID)\*\*.

\- \*\*Service:\*\* A background process running without a user window (e.g., Windows Defender, DHCP).



\### 4. Filesystems (NTFS vs FAT32 vs ext4)

\- \*\*FAT32:\*\* Basic filesystem common on USB drives; lacks security permissions.

\- \*\*NTFS (Windows):\*\* Adds \*\*File Permissions (ACLs)\*\*, \*\*Encryption support\*\* (BitLocker/EFS), and \*\*Journaling\*\* (crash recovery).

\- \*\*ext4:\*\* Standard Linux filesystem with permissions and journaling.



\### 5. Users, Permissions \& Least Privilege

\- \*\*Administrator:\*\* Full system control (can install software, change firewall/system settings).

\- \*\*Standard User:\*\* Limited permissions for daily work.

\- \*\*Least Privilege:\*\* Give users/programs only the minimum access needed for their task. Using a Standard User daily limits what malware can do if executed accidentally.



\---



\## Part 2: Mini Project — Windows Security Tour

Hands-on inspection of the 5 key places a defender checks on Windows:



| Area | Tool / Command Used | Normal Example Observed | Suspicious Sign to Watch For |

| :--- | :--- | :--- | :--- |

| \*\*1. Running Processes\*\* | Task Manager \& `Get-Process \\| Select-Object ProcessName, Id, Path` | `chrome.exe` in `Program Files`, `ApplicationFrameHost.exe` in `System32` | System-like names (e.g., `scvhost`) running from `Downloads` or `Temp` |

| \*\*2. Background Services\*\* | `services.msc` \& `Get-Service \\| Where-Object {$\_.Status -eq "Running"}` | `BFE` (Base Filtering Engine), `CryptSvc` (Cryptographic Services) | Random service name with blank description or unknown path |

| \*\*3. Startup \& Scheduled Tasks\*\* | Task Manager → Startup apps, `Task Scheduler` | `SecurityHealthSystray` (Windows Security), `chrome` | Unknown `.ps1` or `.bat` scripts set to run at logon (\*\*Persistence\*\*) |

| \*\*4. Registry Startup (Read-Only)\*\* | `Get-ItemProperty "HKCU:\\Software\\Microsoft\\Windows\\CurrentVersion\\Run"` | `OneDrive` and `GoogleChromeAutoLaunch` | Encoded PowerShell commands or executables pointing to `Temp` |

| \*\*5. Defender \& Event Viewer\*\* | `Windows Security` → Protection history, `eventvwr.msc` | System \& Security logs active and recording OS events | Multiple Event ID `4625` (failed logons) followed by `4624` (success) |



\### Key Lesson Learned

Unfamiliar process names are not automatically malicious (e.g., `ApMsgFwd` is a normal Dell/Alps touchpad driver). Defenders always verify \*\*file path, description, and publisher\*\* instead of guessing.

