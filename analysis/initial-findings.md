# Initial findings — VISFX Titles.dll

Analysis date: 2026-12-11

## Verified from the supplied binary

- File size: 8,159,232 bytes.
- PE format: PE32, Intel 386 (32-bit).
- File type: Windows DLL.
- CLR runtime header is present at data-directory index 14.
- CLR import is `mscoree.dll!_CorDllMain`, consistent with a managed .NET assembly.
- PE sections reported by GNU objdump: `.text`, `.rsrc`, `.reloc`.
- The resource section contains a resource payload of 0x39c bytes.
- UTF-16 string extraction exposes an embedded font named **Monocraft**, Regular, version 4.2, with attribution to Idrees Hassan / Monocraft.

## Obfuscation indicators

- Ordinary ASCII extraction is dominated by high-entropy-looking fragments rather than readable identifiers or application strings.
- UTF-16 extraction reveals some embedded font metadata but does not expose a useful inventory of application strings.
- This is consistent with encrypted/encoded strings and/or packed/obfuscated managed metadata, but does not by itself identify the obfuscator or prove the exact string encryption scheme.

## Not yet established

- Exact type and method counts.
- Whether identifiers are zero-width Unicode, invalid metadata names, or another naming transformation.
- String decryption algorithm and key derivation.
- Whether control-flow obfuscation, anti-decompiler tricks, or runtime assembly loading are present.
- UI/rendering technology and native dependencies.

These require parsing the CLR metadata and IL, then tracing string-producing methods. Do not treat earlier unverified metadata-count estimates as confirmed.
