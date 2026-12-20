# Compare-VM (fix incompatibilities)
## Viewing VM-Configuration only with VMCX-File (Load it in a Variable)

``` powershell
$vm = compare-vm "<Path_to_the_VMConfiguration-File.vmcx>" -Register
$vm.vm.HardDrives
```

## Incompatibilities

### Show all incompatibilities

``` powershell
$VM.Incompatibilities
```

### Remove the incompatibilities (for example the Harddiskdrive)

``` powershell
$VM.Incompatibilities[0].Source | Remove-VMHardDiskDrive
```

### Import the VM without incompatibilities (removed incompatibilities)

``` powershell
Import-VM -CompatibilityReport $vm
```

*More Information: <https://www.altaro.com/hyper-v/using-compare-vm/>*


