# Pafish (Paranoid Fish) - Pseudo-code Description

Pafish is a tool designed to detect analysis environments (virtual machines, sandboxes, and debuggers) using techniques commonly employed by malware.

## Main Execution Flow

```
FUNCTION main()
    INITIALIZE console colors and log file
    PRINT Pafish header

    GET Windows version and CPU vendor string

    // DEBUGGER DETECTION
    IF IsDebuggerPresent() THEN
        REPORT "Debugger traced using IsDebuggerPresent()"
    END IF

    IF Windows version < Vista THEN
        IF OutputDebugString() causes no error THEN
            REPORT "Debugger traced using OutputDebugString()"
        END IF
    END IF

    // CPU VM DETECTION
    IF average difference between RDTSC timestamps > threshold THEN
        REPORT "CPU VM traced (RDTSC timing)"
    END IF

    IF average difference between RDTSC timestamps with forced VM exit > threshold THEN
        REPORT "CPU VM traced (RDTSC with forced VM exit)"
    END IF

    IF Hypervisor bit in CPUID feature bits is set THEN
        REPORT "CPU VM traced (Hypervisor bit)"
    END IF

    IF CPUID vendor matches known VM vendors (KVM, Microsoft Hv, VMware, Xen) THEN
        REPORT "CPU VM traced (CPUID vendor name)"
    END IF

    // GENERIC SANDBOX DETECTION
    IF Mouse cursor position doesn't change after Sleep(2000) THEN
        REPORT "Sandbox traced (No mouse activity)"
    END IF

    IF Username contains "SANDBOX", "VIRUS", or "MALWARE" THEN
        REPORT "Sandbox traced (Suspicious username)"
    END IF

    IF Executable path contains "\\SAMPLE", "\\VIRUS", or "SANDBOX" THEN
        REPORT "Sandbox traced (Suspicious path)"
    END IF

    IF Files "sample.exe" or "malware.exe" exist in any drive root THEN
        REPORT "Sandbox traced (Common sample names)"
    END IF

    IF Disk size <= 60 GB THEN
        REPORT "Sandbox traced (Small disk size)"
    END IF

    IF Sleep(500) takes significantly less than 500ms THEN
        REPORT "Sandbox traced (Sleep() is patched)"
    END IF

    IF Number of Processors < 2 THEN
        REPORT "Sandbox traced (Low CPU count)"
    END IF

    // HOOK DETECTION
    IF DeleteFileW function start contains a jump instruction and is not the standard trampoline THEN
        REPORT "Hooks traced (DeleteFileW hooked)"
    END IF

    // SANDBOXIE DETECTION
    IF GetModuleHandle("sbiedll.dll") is not NULL THEN
        REPORT "Sandboxie traced"
    END IF

    // WINE DETECTION
    IF "wine_get_unix_file_name" is exported by kernel32.dll THEN
        REPORT "Wine traced"
    END IF

    // VIRTUALBOX DETECTION
    CHECK for VirtualBox specific:
        - Registry keys (Scsi Identifier, SystemBiosVersion, Guest Additions, etc.)
        - Driver files (VBoxMouse.sys, VBoxGuest.sys, etc.)
        - System files (vboxdisp.dll, vboxhook.dll, etc.)
        - MAC address starting with 08:00:27
        - Pseudo devices (\\.\VBoxMiniRdrDN, etc.)
        - Tray window (VBoxTrayToolWndClass)
        - Network shares ("VirtualBox Shared Folders")
        - Processes (vboxservice.exe, vboxtray.exe)

    // VMWARE DETECTION
    CHECK for VMware specific:
        - Registry keys (Scsi Identifier, VMware Tools)
        - Driver files (vmmouse.sys, vmhgfs.sys)

    // QEMU DETECTION
    CHECK for QEMU specific:
        - Registry keys (Scsi Identifier, SystemBiosVersion)

    RESTORE console colors and EXIT
END FUNCTION
```

## Utility Functions

- **pafish_exists_regkey(key, subkey)**: Checks if a Windows registry key exists.
- **pafish_exists_regkey_value_str(key, subkey, value, lookup)**: Checks if a registry value contains a specific substring (case-insensitive).
- **pafish_exists_file(filename)**: Checks if a file exists using `GetFileAttributes`.
- **write_log(message)**: Appends a message to `pafish.log`.
- **write_trace(product)**: Creates an empty file named after the detected environment as a marker.
