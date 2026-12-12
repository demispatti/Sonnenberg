# Windows 11 Explorer integration test

Use an authorized Windows 11 test PC or a disposable VM. A Windows 11 ARM64 VM can cover the ARM64 run; note the VM and Windows build in your report. Run x64 separately on a Windows 11 x64 system and report which architectures you tested. CI smoke tests do not verify how the commands appear or behave in Explorer. Do not register loose CI DLLs with `regsvr32`.

## Before testing

1. Record the Windows edition, build number, CPU architecture, display scaling, and Explorer theme.
2. Download `Sonnenberg-Explorer-1.1.4.60-testsigned-x64-arm64.zip` from the [1.1.4.60 prerelease](https://github.com/demispatti/Sonnenberg/releases/tag/1.1.4.60). In PowerShell, run `Get-FileHash .\Sonnenberg-Explorer-1.1.4.60-testsigned-x64-arm64.zip -Algorithm SHA256` and compare the result with the SHA-256 shown for the ZIP under [release assets](https://github.com/demispatti/Sonnenberg/releases/expanded_assets/1.1.4.60). Stop if they differ.
3. Uninstall any previous Sonnenberg build. Restart Explorer or reboot after removing an older build. If testing both the native and legacy builds, install and test them separately.
4. Extract the complete ZIP. Before installing, note the thumbprint of the `.cer` matching the test PC's architecture, and check whether that exact certificate is already present in **Certificates (Local Computer) > Trusted People > Certificates** (`certlm.msc`). Record this so you can tell whether the test added it.

## Install and registration

1. From **Windows PowerShell** running as Administrator, change to the extracted folder and run `.\Install-Sonnenberg.ps1`. The script selects the native x64 or ARM64 MSIX, checks that its signer matches the bundled certificate, and adds that certificate to the machine's **Trusted People** store if needed. These packages are test-signed and intended only for testing.
2. Confirm the installed package has the expected publisher, product name, version, and architecture.
3. Restart Explorer if needed to see the new commands. Confirm Explorer stays responsive and does not repeatedly restart.

## Context-menu behavior

Test a normal file, a text file, a folder, a directory background, a shortcut to a file, and a shortcut to a folder.

1. For selected items in the primary Windows 11 menu, use Windows' **Copy as path** and Sonnenberg's **Copy path with forward slashes**. Paste each result into Notepad and compare it with the selection. Repeat with multiple selected items. Check that Sonnenberg does not show a duplicate Windows-style copy command there.
2. Right-click the empty background of an open folder. Verify Sonnenberg's **Copy Path** copies the current folder path.
3. Check that other commands appear only where applicable and that no duplicates appear.
4. If testing the legacy SharpShell build, verify it appears under **Show more options**. Record that run separately; the native preview's path-command rules do not apply to it.
5. Open PowerShell and Command Prompt; verify the working directory and that paths containing spaces, umlauts, apostrophes, and non-Latin characters work.
6. Count lines in files containing CRLF, LF, empty lines, whitespace-only lines, UTF-8 text, and a large file. Compare the results with a trusted editor.
7. Repeat with light/dark themes and 100%/150% display scaling; verify icons and text remain legible.

## Reliability and security

1. Rapidly open the menu 20 times and verify Explorer does not hang or leak visible processes.
2. Test an inaccessible folder and a very long path; verify a clear error is shown and Explorer stays alive.
3. Verify commands do not execute content from the selected filename and do not open a shell with unexpected elevation.
4. Sign out and back in, then reboot. Confirm registration persists and Explorer starts normally.
5. Uninstall Sonnenberg and confirm its menu entries and package are gone. If the installer added the test certificate and it is no longer needed, remove only the certificate with the recorded thumbprint from **Certificates (Local Computer) > Trusted People > Certificates**. Leave certificates that were already present in place.

## Report

Include the Windows build, CPU architecture, release link, ZIP SHA-256, pass/fail for each step, and screenshots of a selection and a folder background in the primary menu. Include legacy menu screenshots only if you tested that build. Note any related Event Viewer entries under **Windows Logs → Application**.
