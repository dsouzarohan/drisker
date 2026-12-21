# Immediate plan

## Windows driver inventory research

[Milestone 6](ROADMAP.md#6-windows-hardware-and-driver-inventory) is the current
focus. Filesystem accounting stays in milestone 3. No driver command exists yet.

- [x] Confirm [scanner PR #3](https://github.com/dsouzarohan/drisker/pull/3)
  merged at `d051970`. Fetched origin/main matches the scanner branch tree.
  [Milestone 2](ROADMAP.md#2-basic-read-only-disk-scanning) retains CI evidence.
- [x] Compare [Driver Booster's offline workflow](https://www.iobit.com/en/knowledge-offline-driver-updater-instructions-293.php)
  with [Windows driver selection](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/how-windows-selects-a-driver-for-a-device).
  Inventory can stand alone. A newer version alone cannot establish suitability.
- [ ] Confirm the scope of the one-device experiment below. If Windows is
  unavailable, draft a synthetic record with missing fields and list the
  assumptions to check later. Leave native verification open.
- [ ] Compare one present device with Device Manager on Windows. Record which
  properties are available and how missing values and errors appear. Keep
  machine identifiers local. Use synthetic records for automated tests.
- [ ] Use the results to define text/JSON behavior and choose the Rust
  integration before implementing the command.

## Proposed experiment

Use [Get-PnpDevice -PresentOnly](https://learn.microsoft.com/en-us/powershell/module/pnpdevice/get-pnpdevice?view=windowsserver2025-ps)
and [Get-PnpDeviceProperty](https://learn.microsoft.com/en-us/powershell/module/pnpdevice/get-pnpdeviceproperty?view=windowsserver2025-ps)
as a local reference. For one instance, inspect name, class, hardware and
compatible IDs, provider, version, date, INF and the
[ID Windows matched](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/devpkey-device-matchingdeviceid).
Distinguish an unavailable property from a device with no installed driver.

Start in a non-elevated Windows PowerShell session. Pick a device you can
identify in Device Manager and paste its instance ID at the prompt.

```powershell
Get-PnpDevice -PresentOnly | Format-List Class, FriendlyName, Status, InstanceId
$instance = Read-Host 'Device instance ID'
Get-PnpDeviceProperty -InstanceId $instance | Format-List KeyName, Type, Data
```

Record the Windows version, access level, and which fields agreed, differed,
were absent or returned errors. Keep raw output local. A device instance ID
selects the device to query. Compare the matched ID with its hardware and
compatible IDs to understand which identifier Windows used for the driver.

## Open design choices

`drisker driver list` with optional `--json` is a proposed interface. Decide
how to represent missing fields and partial failures before coding. Compare
SetupAPI and Configuration Manager for native enumeration and property reads.
PowerShell is a reference for the experiment. Assess safe bindings before revisiting the
crate's unsafe-code ban. Keep update searches, downloads and installation
out of this increment. No Windows inventory has been run.
