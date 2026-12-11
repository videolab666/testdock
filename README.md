# VISFX Titles reverse-engineering workspace

This repository is the working area for analysis of the supplied `VISFX Titles.dll`.

## Current status

- The initial PE/CLR inspection is documented in [analysis/initial-findings.md](analysis/initial-findings.md).
- A GitHub Actions workflow is present at [Decompile VISFX Titles](.github/workflows/decompile-visfx.yml).
- The workflow uses ILSpy to reconstruct a C# project and uploads it as a downloadable Actions artifact.

## One required upload step

The GitHub connector available in this session can create and edit text files and Git objects, but it does not expose a binary-file upload operation. I therefore cannot safely transfer the 8.16 MB DLL into the repository directly from this session.

Please upload the original DLL once through the GitHub web interface:
1. Open the repository and choose **Add file → Upload files**.
2. Create/select the `input` folder and upload the file with its original name: `VISFX Titles.dll`.
3. Commit it to `main`.

Because you explicitly authorized publication, the repository may remain public. Once the DLL is committed, the workflow is configured to run on that push; it can also be started manually from **Actions → Decompile VISFX Titles → Run workflow**.

## Expected output

The workflow artifact contains the reconstructed C# project, plus a SHA-256 and basic binary inventory.

Decompilation does not automatically reverse encrypted strings, control-flow virtualization, or runtime-generated code. Those require a second analysis pass over the reconstructed IL and the relevant runtime routines. The result is reconstructed source, not the original project.
