This is a series of articles on developing your own operating system. We will be focusing on modern techniques, like UEFI booting and 64-bit assembly, and everything will be created from scratch. I will be going step-by-step, explaining every tool we use and every line of code, so that you have a thorough understanding of the process. You should be able to copy-paste these steps and get the same results I am describing. In addition, we will be doing this on Windows and using the tools available on this platform only. OS development is almost exclusively done on UNIX-like systems because the tools are more readily available and documented. I hope to show you how easy this is to do on Windows too. <h3>Requirements</h3> <ul> <li>Windows 10</li> <li><a href="https://visualstudio.microsoft.com/downloads/" target="_blank" rel="noopener">Microsoft Visual Studio 17</a></li> <li><a href="https://www.nasm.us" target="_blank" rel="noopener">NASM 2.14</a> (win64) or higher</li> </ul> The techniques described in these articles have been tested on <strong>Windows 10</strong> only. They may work on Windows 7 or 8, but this has not been confirmed. Please install the <strong>Microsoft Visual Studio</strong> and <strong>NASM</strong> requirements before proceeding. <h3>What is UEFI ?</h3> <a href="http://uefi.org/specifications" target="_blank" rel="noopener">UEFI</a> is the firmware that loads up during a computer's boot process. It provides runtime and boot services to the operating system and it's loader. It is a replacement for the legacy BIOS that has been prevalent since <a href="https://en.wikipedia.org/wiki/CP/M" target="_blank" rel="noopener">CP/M</a> first started using one in 1975. UEFI provides support for larger hard drives, more security features and the handling of mouse, text and graphics. Most modern computers ship with UEFI support and by 2020 this will be ubiquitous because Intel plans on <a href="http://www.uefi.org/sites/default/files/resources/Brian_Richardson_Intel_Final.pdf" target="_blank" rel="noopener">ending their support</a> for legacy BIOS systems. This means your OS will need to use UEFI booting techniques to stay relevant in the near future. <h3>Creating a Virtual Hard Disk for UEFI</h3> The UEFI specification allows you to create applications that the firmware can run during the boot process. This is what we will use to load the operating system. These applications must be stored on a FAT12, FAT16 or FAT32 file system and located on a hard disk with a GPT partition. So our first step is to create a virtual hard disk to store the application on. Launch <strong>Visual Studio 2017</strong> &gt; <strong>x64 Native Tools Command Prompt for VS 2017</strong> by right-clicking on it and choosing <strong>More</strong> &gt; <strong>Run as administrator</strong>. This will allow you to run system commands without Windows asking for your permission every time. <ul> <li>Run the native, disk partitioning program in Windows.</li> </ul> <pre><strong>Administrator: x64 Native Tools Command Prompt for VS 2017</strong><code>diskpart</code></pre> <ul> <li>Create a 300MB virtual hard disk. The minimum size for a GPT disk, with a EFI partition, is 100MB.</li> </ul> <pre><strong>Administrator: x64 Native Tools Command Prompt for VS 2017 - diskpart</strong><code>create vdisk file=C:\kernel.vhd maximum=300</code></pre> <ul> <li>Select the virtual hard disk you created. All commands will now apply to this disk only.</li> </ul> <pre><strong>Administrator: x64 Native Tools Command Prompt for VS 2017 - diskpart</strong><code>select vdisk file=C:\kernel.vhd</code></pre> <ul> <li>Attach the virtual hard disk so that Windows can see it. This is similar to mounting a disk on other OSes.</li> </ul> <pre><strong>Administrator: x64 Native Tools Command Prompt for VS 2017 - diskpart</strong><code>attach vdisk</code></pre> <ul> <li>Update the virtual hard disk to use a GPT partitioning scheme.</li> </ul> <pre><strong>Administrator: x64 Native Tools Command Prompt for VS 2017 - diskpart</strong><code>convert gpt</code></pre> <ul> <li>Create a 100MB partition for EFI.</li> </ul> <pre><strong>Administrator: x64 Native Tools Command Prompt for VS 2017 - diskpart</strong><code>create partition efi size=100</code></pre> <ul> <li>Create a primary partition for the remaining space.</li> </ul> <pre><strong>Administrator: x64 Native Tools Command Prompt for VS 2017 - diskpart</strong><code>create partition primary</code></pre> <ul> <li>Format the entire volume as FAT32. This is the most commonly supported file system for UEFI firmware.</li> </ul> <pre><strong>Administrator: x64 Native Tools Command Prompt for VS 2017 - diskpart</strong><code>format fs=fat32 quick</code></pre> <ul> <li>Assign a drive letter to the virtual hard disk so that we can copy files to it.</li> </ul> <pre><strong>Administrator: x64 Native Tools Command Prompt for VS 2017 - diskpart</strong><code>assign letter=V</code></pre> <ul> <li>Exit and create the directory structure that UEFI requires when looking for a boot application.</li> </ul> <pre><strong>Administrator: x64 Native Tools Command Prompt for VS 2017</strong><code>mkdir V:\EFI mkdir V:\EFI\BOOT</code></pre> You now have a virtual hard disk that is ready to accept a UEFI application. <h3>Creating a UEFI Application</h3> There are only a few UEFI libraries out there. They all are difficult to understand, add a lot of overhead and obscure what is really going on. Instead, we will write our own UEFI application in <strong>NASM</strong> using only the functionality we need.

#### kernel.asm

<pre><code>; Copyright 2018-2019 Brian Otto @ https://hackerpulp.com 
; 
; Permission to use, copy, modify, and/or distribute this software for any 
; purpose with or without fee is hereby granted, provided that the above 
; copyright notice and this permission notice appear in all copies. 
; 
; THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES WITH 
; REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF MERCHANTABILITY 
; AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR ANY SPECIAL, DIRECT, 
; INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES WHATSOEVER RESULTING FROM 
; LOSS OF USE, DATA OR PROFITS, WHETHER IN AN ACTION OF CONTRACT, NEGLIGENCE 
; OR OTHER TORTIOUS ACTION, ARISING OUT OF OR IN CONNECTION WITH THE USE OR 
; PERFORMANCE OF THIS SOFTWARE.

; generate 64-bit code
bits 64

; contains the code that will run
section .text

; allows the linker to see this symbol
global _start

; see http://www.uefi.org/sites/default/files/resources/UEFI Spec 2_7_A Sept 6.pdf#G8.1001729
struc EFI_TABLE_HEADER
&nbsp;&nbsp;&nbsp;&nbsp;.Signature  RESQ 1
&nbsp;&nbsp;&nbsp;&nbsp;.Revision   RESD 1
&nbsp;&nbsp;&nbsp;&nbsp;.HeaderSize RESD 1
&nbsp;&nbsp;&nbsp;&nbsp;.CRC32      RESD 1
&nbsp;&nbsp;&nbsp;&nbsp;.Reserved   RESD 1
endstruc

; see http://www.uefi.org/sites/default/files/resources/UEFI Spec 2_7_A Sept 6.pdf#G8.1001773
struc EFI_SYSTEM_TABLE
&nbsp;&nbsp;&nbsp;&nbsp;.Hdr                  RESB EFI_TABLE_HEADER_size
&nbsp;&nbsp;&nbsp;&nbsp;.FirmwareVendor       RESQ 1
&nbsp;&nbsp;&nbsp;&nbsp;.FirmwareRevision     RESD 1
&nbsp;&nbsp;&nbsp;&nbsp;.ConsoleInHandle      RESQ 1
&nbsp;&nbsp;&nbsp;&nbsp;.ConIn                RESQ 1
&nbsp;&nbsp;&nbsp;&nbsp;.ConsoleOutHandle     RESQ 1
&nbsp;&nbsp;&nbsp;&nbsp;.ConOut               RESQ 1
&nbsp;&nbsp;&nbsp;&nbsp;.StandardErrorHandle  RESQ 1
&nbsp;&nbsp;&nbsp;&nbsp;.StdErr               RESQ 1
&nbsp;&nbsp;&nbsp;&nbsp;.RuntimeServices      RESQ 1
&nbsp;&nbsp;&nbsp;&nbsp;.BootServices         RESQ 1
&nbsp;&nbsp;&nbsp;&nbsp;.NumberOfTableEntries RESQ 1
&nbsp;&nbsp;&nbsp;&nbsp;.ConfigurationTable   RESQ 1
endstruc

; see http://www.uefi.org/sites/default/files/resources/UEFI Spec 2_7_A Sept 6.pdf#G16.1016807
struc EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL
&nbsp;&nbsp;&nbsp;&nbsp;.Reset             RESQ 1
&nbsp;&nbsp;&nbsp;&nbsp;.OutputString      RESQ 1
&nbsp;&nbsp;&nbsp;&nbsp;.TestString        RESQ 1
&nbsp;&nbsp;&nbsp;&nbsp;.QueryMode         RESQ 1
&nbsp;&nbsp;&nbsp;&nbsp;.SetMode           RESQ 1
&nbsp;&nbsp;&nbsp;&nbsp;.SetAttribute      RESQ 1
&nbsp;&nbsp;&nbsp;&nbsp;.ClearScreen       RESQ 1
&nbsp;&nbsp;&nbsp;&nbsp;.SetCursorPosition RESQ 1
&nbsp;&nbsp;&nbsp;&nbsp;.EnableCursor      RESQ 1
&nbsp;&nbsp;&nbsp;&nbsp;.Mode              RESQ 1
endstruc

loopForever:
&nbsp;&nbsp;&nbsp;&nbsp;jmp loopForever

_start:
&nbsp;&nbsp;&nbsp;&nbsp;; reserve space for 4 arguments
&nbsp;&nbsp;&nbsp;&nbsp;sub rsp, 4 * 8

&nbsp;&nbsp;&nbsp;&nbsp;; rdx points to the EFI_SYSTEM_TABLE structure
&nbsp;&nbsp;&nbsp;&nbsp;; which is the 2nd argument passed to us by the UEFI firmware
&nbsp;&nbsp;&nbsp;&nbsp;; adding 64 causes rcx to point to EFI_SYSTEM_TABLE.ConOut
&nbsp;&nbsp;&nbsp;&nbsp;mov rcx, [rdx + 64]

&nbsp;&nbsp;&nbsp;&nbsp;; load the address of our string into rdx
&nbsp;&nbsp;&nbsp;&nbsp;lea rdx, [rel strHello]

&nbsp;&nbsp;&nbsp;&nbsp;; EFI_SYSTEM_TABLE.ConOut points to EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL
&nbsp;&nbsp;&nbsp;&nbsp;; call OutputString on the value in rdx
&nbsp;&nbsp;&nbsp;&nbsp;call [rcx + EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL.OutputString]

&nbsp;&nbsp;&nbsp;&nbsp;; loop forever so we can see the string before the UEFI application exits
&nbsp;&nbsp;&nbsp;&nbsp;jmp loopForever codesize equ $ - $$

; contains nothing - but it is required by UEFI
section .reloc

; contains the data that will be displayed
section .data
&nbsp;&nbsp;&nbsp;&nbsp;; this must be a Unicode string
&nbsp;&nbsp;&nbsp;&nbsp;strHello db __utf16__ `Hello World !\0`

datasize equ $ - $$
</code></pre>
<ul> <li>Save this to <strong>C:\kernel.asm</strong> and assemble it with NASM. This will create a <strong>C:\kernel.obj</strong> file.</li> </ul> <pre><strong>Administrator: x64 Native Tools Command Prompt for VS 2017</strong><code>nasm -f win64 kernel.asm</code></pre> <ul> <li>Link the object file as a UEFI application and set its entry point.</li> <li>This will create a <strong>C:\kernel.efi</strong> file, which is a PE32+ DLL with a EFI subsystem.</li> </ul> <pre><strong>Administrator: x64 Native Tools Command Prompt for VS 2017</strong><code>link /subsystem:EFI_APPLICATION /entry:_start kernel.obj</code></pre> <ul> <li>Copy the UEFI application to the virtual hard disk. It must be named <strong>BOOTX64.EFI</strong> for the firmware to find it.</li> </ul> <pre><strong>Administrator: x64 Native Tools Command Prompt for VS 2017</strong><code>copy kernel.efi V:\EFI\BOOT\BOOTX64.EFI</code></pre> <ul> <li>Detach the virtual hard disk so that other applications can use it.</li> </ul> <pre><strong>Administrator: x64 Native Tools Command Prompt for VS 2017 - diskpart</strong><code>diskpart select vdisk file=C:\kernel.vhd detach vdisk exit</code></pre> <h3>Running the UEFI Application</h3> You have two options to run your UEFI application. You can emulate a UEFI device using <a href="https://www.qemu.org" target="_blank" rel="noopener">Qemu</a> or you can write the virtual hard disk to a USB drive and boot it using a real computer. Using Qemu is the preferred method, since it can be scripted and has a fast boot time. This will allow you to test and debug changes quickly. <h3>Running the UEFI Application with Qemu</h3> <ul> <li>Install <a href="https://qemu.weilnetz.de/w64/" target="_blank" rel="noopener">Qemu</a> for Windows (64 bit)</li> <li>Download a UEFI firmware image for OVMF x64 <ul> <li>TianoCore provides an <a href="https://www.kraxel.org/repos/jenkins/edk2/" target="_blank" rel="noopener">edk2.git-ovmf-x64-XXX.noarch.rpm</a> image</li> <li>Open the RPM using <a href="https://www.7-zip.org" target="_blank" rel="noopener">7zip</a> and extract the following file ... edk2.git-ovmf-x64-XXX.noarch.cpio\.\usr\share\edk2.git\ovmf-x64\OVMF-pure-efi.fd to <strong>C:\OVMF.fd</strong></li> </ul> </li> <li>Run Qemu using the UEFI firmware and your virtual hard disk</li> </ul> <pre><code>"C:\Program Files\Qemu\qemu-system-x86_64" -cpu qemu64 -bios C:\OVMF.fd -drive file=C:\kernel.vhd,format=raw</code></pre> <h3>Running the UEFI Application with USB</h3> <ul> <li>Install <a href="https://rufus.ie" target="_blank" rel="noopener">Rufus</a>, or any application that can create a bootable USB drive</li> <li>Select the <strong>C:\kernel.vhd</strong> file and write it to a USB drive</li> <li>Reboot your computer and enable USB booting in your BIOS</li> <li>Reboot again and the UEFI application should launch</li> </ul> <h3>Next Steps</h3> In the <a href="OSDev-Part2````````">next article</a>, we will automate the build / launch process with a batch script and add more support for the UEFI spec. The UEFI application will also be updated to load a kernel and draw to the screen.``