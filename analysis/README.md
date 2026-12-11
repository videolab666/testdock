# VISFX Titles analysis

## Input

Place the original assembly at:

`input/VISFX Titles.dll`

Do not commit the DLL to a public repository unless redistribution is authorized. If the repository is public, prefer a private fork/repository or upload the binary as a private workflow artifact.

## Run

Push the DLL to `input/` (or use the repository's Actions workflow after placing it there). The workflow installs ILSpy's command-line decompiler, emits a decompiled C# project, and uploads the result as a workflow artifact.

## Analysis sequence

1. Record PE and CLR header properties.
2. Decompile with ILSpy, preserving project structure.
3. Inventory resources and referenced assemblies.
4. Identify the string decoder and call sites.
5. Trace type-name obfuscation and reflection-based lookups.
6. Validate recovered names and strings against IL and runtime behavior.

A decompiler cannot reliably recover original source names or comments when they were removed by obfuscation. The objective is a semantically readable reconstruction, not a byte-for-byte source recovery.
