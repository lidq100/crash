# Amlogic Crash-Tools Changelog


## v1.0 2025-03-25 init repo for crash static
```
    crash8.0.6+, gdb-16.2, static, strip, support --vmap
    * Build crash tool statically linked and stripped.
    * add --vmap args to support vmap stack
    * add --no_refresh args to fix ARM32 parsing errors.
    * Add build script mk.sh
```
## v1.1 2025-06-12 build on ubuntu22 (glibc v2.35), fix for glibc float error
```c
	Fatal signal: Floating point exception
	----- Backtrace -----
	0x51c4f6 ???
	0x6433f7 ???
	0xcff09f ???
	0x7efe0e428d49 __nptl_tls_static_size_for_stack
			../nptl/nptl-stack.h:58
	0x7efe0e428d49 __pthread_early_init
			../sysdeps/nptl/pthread_early_init.h:46
	0x7efe0e428d49 __libc_early_init
			./elf/libc_early_init.c:44
	0xd964a6 ???
	0xd8dd58 ???
	0xd956ce ???
	0xd8dd58 ???
	0xd95a71 ???
	0x43e4a7 ???
	。。。。。。
	0xce7217 ???
	0xce93df ???
	0x44b544 ???
	---------------------
	A fatal error internal to GDB has been detected, further
	debugging is not possible.  GDB will now terminate.
	
	This is a bug, please report it.
```
## v1.2 2025.06.20  add tools uncompress with parameter --umcompress.
```
    Usage: 
        --uncompress [-b|-s] -i [in_file] -o [out_file]
        eg: crash --uncompress -b -i ./crashdump-1.bin -o ./DUMP

    Parameter:
        --uncompress: Use uncompress. All following parameters apply to this feature.
         -s: for old ramdump(bl2z), can only uncompress small ddr.
         -b: for new ramdump(bl33z), can also uncompress big ddr(2G/4G/8G)
         -i: input compress DUMP file. eg: ./crash-dump-1.bin
         -o: output uncompress DUMP file. eg: ./DUMP
         -d: set debug level. Default 0, and set to 1 to output more logs.
         -h: show this help info.
```

## v1.3 2025.10.22 build on ubuntu22 (glibc v2.35), fix for BFD(no support zstd):
```
error info:
warning: BFD: /home/lidq/3_ramdump_bin/bug_fix/t7c_no_zstd/vmlinux: section .debug_aranges is compressed with zstd, but BFD is not built with zstd support
"/home/lidq/3_ramdump_bin/bug_fix/t7c_no_zstd/./vmlinux": not in executable format: file format not recognized

fix :
sudo apt update && sudo apt install -y build-essential pkg-config libzstd-dev libzstd1 liblzma-dev zlib1g-dev
```

## v1.4 2026.09.22  update crash v9.0.3, fix irq -s, kmem -i error
```
aml: add aml_patch apply script and hook into mk.sh
    aml_patch list:
    - aml_patch/0001-support-irq-s-for-aarch32.patch
    - aml_patch/0002-fix-kmem-i-s-error.patch
```


## aml 2026.12.15  minidump arm32/arm64 adaptation + ext command
```
aml_patch list:
- aml_patch/0003-aml-minidump-arm32-arm64-adaptation-for-page-table-m.patch
- aml_patch/0004-ext-add-ext-command-for-minidump-ext-drv-data-blocks.patch

features:
- netdump: store PT_LOAD p_vaddr span, vaddr fallback in read_netdump
- arm: modules_vaddr/end override from vmcoreinfo (aml 6.12 arm32 band)
- task: safe_stack_dump pre-checks per-page accessibility
- ext: new command for minidump_ext_drv_dump() data blocks
  (list / tag / -a / -s string / -d hexdump, amldata block format)
```


## v1.6 2026.12.24  auto KASLR relocation from VMCOREINFO KERNELOFFSET
```
aml_patch list:
- aml_patch/0005-symbols-support-vmcoreinfo-KASLR-via-KERNELOFFSET.patch

features:
- symbols: when a dump exports KERNELOFFSET in its VMCOREINFO note but
  has no SYMBOL(_stext) (e.g. Amlogic minidump), derive the relocation
  offset from KERNELOFFSET directly like --kaslr, so crash no longer
  needs a manual --kaslr argument and stops reporting "do not match".
```

## v1.7 2026.12.24  quiet expected fill_task_struct read errors + vmlinux version check
```
aml_patch list:
- aml_patch/0006-task-quiet-fill_task_struct-read-errors.patch

features:
- task: fill_task_struct() and fill_mm_struct() now use
  RETURN_ON_ERROR|QUIET in dumpfile mode as well, so a compact minidump
  that omits some task_struct/mm_struct pages no longer floods the
  console with thousands of "read error ..." lines.  NULL return
  semantics are unchanged; crash -d 1 still prints the individual
  read errors.
- kernel: print the minidump and vmlinux linux version strings, labeled
  with the filenames passed on the command line and aligned on the colon,
  on every startup; if
  they do not match, print a prominent ERROR block before the existing
  version inconsistency warning, prompting the user to replace vmlinux
  (Google GKI-2.0 vmlinux is symbols/vmlinux.tar.gz, AML NON-GKI
  vmlinux is symbols/vmlinux).
```
