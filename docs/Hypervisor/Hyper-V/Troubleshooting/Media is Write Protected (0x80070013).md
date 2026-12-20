# Media is Write Protected (0x80070013)
## Error

**"Media is Write Protected" Error or VDS error 80070013 after bringing SAN disk online via Diskpart**

## Cause

*In Windows Server there is a policy new to Windows related to SAN disks. This "SAN policy" determines whether a newly discovered disk is brought online or remains offline, and whether it is made read/write or remains read-only.*

## Solution

- Run DiskPart
- List and select the disk that needs to be made available:

    ```text
    LIST DISK
    SELECT DISK <disk #>
    ```

- If the disk is offline, bring it online by running:

    ```text
    ONLINE DISK
    ```

- View the attributes by running:

    ```text
    DETAIL DISK
    ```

- To clear the read only flag run:

    ```text
    ATTRIBUTE DISK CLEAR READONLY
    ```

- Exit DiskPart

More information: <https://support.microsoft.com/de-ch/help/971436/you-may-see-media-is-write-protected-error-or-vds-error-80070013-after>


