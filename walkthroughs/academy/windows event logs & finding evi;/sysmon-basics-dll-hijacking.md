# Windows Event Logs & Finding Evil: Sysmon Basics Assessment

**Platform:** Hack The Box Academy
**Module:** Windows Event Logs & Finding Evil
**Section:** Sysmon Basics (skills assessment)
**Topics:** Sysmon, Event ID 7 (Image Loaded), DLL hijacking, reflective DLL, file hashing

> Flags and answers are redacted. This write-up covers method and reasoning only.

---

## Objective

Replicate the DLL hijacking attack from the section, then identify the SHA256 hash of the malicious `WININET.dll` using Sysmon logs.

Resources on the target:
- `C:\Tools\Sysmon`
- `C:\Tools\Reflective DLLInjection`

## Environment

- Windows 10 target (spawned Academy VM), connected over RDP
- Sysmon v14.16, running as a service
- Event Viewer for log analysis

```bash
xfreerdp /v:<TARGET_IP> /u:Administrator /p:'<REDACTED>' /dynamic-resolution
```

## Approach

Sysmon only logs what its config allows. The default config filters out many image loads (Event ID 7), so the first job is to make sure DLL loads are captured. After that, run the attack and find the load event in the logs.

## Steps

### 1. Confirm Sysmon is running
Task Manager > **Services** tab > check that the Sysmon service is running.

### 2. Edit the Sysmon config to capture Event ID 7
1. Open `C:\Tools\Sysmon\sysmonconfig-export.xml` in Notepad.
2. Search (Ctrl+F) for `SYSMON EVENT ID 7`.
3. Change the rule from `include` to `exclude`. An empty exclude list means nothing is filtered out, so every image load is logged.

### 3. Apply the updated config
```cmd
cd C:\Tools\Sysmon
sysmon.exe -c sysmonconfig-export.xml
```
Expected output ends with `Configuration file validated.` and `Configuration updated.`

### 4. Verify Event ID 7 is now logged
Event Viewer > Applications and Services Logs > Microsoft > Windows > Sysmon > Operational. Event ID 7 entries should now appear.

### 5. Stage the DLL hijack
Copy `calc.exe` to the desktop, and copy the reflective DLL next to it under the name `WININET.dll`:
```cmd
copy C:\Windows\System32\calc.exe C:\Users\Administrator\Desktop\calc.exe
copy "C:\Tools\Reflective DLLInjection\reflective_dll.x64.dll" C:\Users\Administrator\Desktop\WININET.dll
```
**Why it works:** Windows searches the application's own directory before System32. A `calc.exe` running from the desktop therefore loads the fake `WININET.dll` sitting beside it instead of the legitimate one.

### 6. Run the attack
Launch `C:\Users\Administrator\Desktop\calc.exe`.

### 7. Find the malicious load in the logs
1. In the Sysmon Operational log, **Filter Current Log** > Event ID `7`.
2. Use **Find** to search for `calc.exe`, then step through matches with Find Next.
3. Look for the event where `calc.exe` loaded `WININET.dll` from the **Desktop** path, not System32.
4. In the event details, read the `Hashes` field and take the **SHA256** value.

### 8. (Optional) Cross-check the hash
```powershell
Get-FileHash C:\Users\Administrator\Desktop\WININET.dll -Algorithm SHA256
```
The output should match the hash in the Sysmon event.

## Answer

`<REDACTED>`

## Key Takeaways

- Sysmon is only as useful as its config. Check which events are filtered before trusting an empty search.
- Event ID 7 shows both the path a DLL loaded from and its hashes. A well-known DLL name loading from a user-writable folder is a strong DLL hijacking indicator.
- Hashes from Sysmon can be pivoted on in threat intel tools such as VirusTotal.

## Notes / Screenshots

_Add your own screenshots and observations here after running through the steps._
