# Drive Mount for macOS

A smart, user-friendly bash script for mounting external drives on macOS with support for encrypted and normal filesystems via `anylinuxfs`.

## Features

✅ **Smart Drive Detection**
- Automatically detects external physical drives only
- Hides system partitions (EFI, Recovery, MSR, etc.)
- Shows mount status and encryption status for each drive

✅ **Encryption Support**
- Automatically detects BitLocker, LUKS, and other encrypted filesystems
- Prompts for password only when needed
- Stores passwords securely in macOS Keychain for future use

✅ **User-Friendly Interface**
- Clean, color-coded output with intuitive status indicators
- 🔒 = Encrypted drive
- 🔗 = Already mounted
- ⭘ = Not mounted
- Clear success/error messages

✅ **Filesystem Support**
- BitLocker
- NTFS / exFAT / FAT32
- ext2 / ext3 / ext4
- LUKS encryption
- Any filesystem supported by `anylinuxfs`

✅ **Password Management**
- Saves passwords to macOS Keychain by partition UUID
- Auto-retrieves saved passwords on future mounts
- Manage saved passwords: view, update, or delete

## Requirements

- macOS 10.12 or later
- `anylinuxfs` installed and properly configured
- `sudo` privileges for mount operations
- Bash 4.0+

### Step 1 — Install anylinuxfs

```bash
brew tap nohajc/anylinuxfs
brew install anylinuxfs
```

### Step 2 — First-time initialization

```bash
anylinuxfs init
```

This initializes anylinuxfs and sets up the required virtual machine environment.

## Installation

1. Clone this repository:
```bash
git clone https://github.com/DevOpsByAlex/drive-mount-mac.git
cd drive-mount-mac
```

2. Make the script executable:
```bash
chmod +x drive-mount
```

3. Move script to system-wide location:
```bash
sudo mv drive-mount /usr/local/bin/drive-mount
sudo chmod +x /usr/local/bin/drive-mount
```

## Usage

### Interactive Mount (Recommended)

```bash
sudo drive-mount
```

This will:
1. Scan all external drives
2. Display available partitions with status
3. Let you select which drive to mount
4. Auto-detect encryption and handle accordingly
5. Save passwords to Keychain if needed

### Check Mount Status

```bash
drive-mount status
```

Shows the current `anylinuxfs` mount status.

### Unmount Current Drive

```bash
sudo drive-mount unmount
```

Cleanly unmounts the currently mounted drive.

### Manage Passwords

**Save a password for future use:**
```bash
sudo drive-mount remember
```

**Remove saved passwords:**
```bash
sudo drive-mount forget
```

### View Help

```bash
drive-mount help
```

## Examples

### Mount an Unencrypted NTFS Drive

```bash
$ sudo drive-mount

Available partitions:

[1] My Drive 1.0 TB disk4s2 ⭘ (not mounted)
    Device : /dev/disk4s2
    Size   : 1.0 TB
    Status : Normal filesystem

Select partition number to mount (or 'q' to quit): 1
Selected: My Drive 1.0 TB disk4s2
✓ No encryption detected. Mounting directly...
→ Mounting /dev/disk4s2...
✓ Mounted successfully!

/dev/disk4s2 on /Volumes/MyDrive (ntfs, uid=502, gid=20, mounted by alex)
```

### Mount an Encrypted BitLocker Drive

```bash
$ sudo drive-mount

Available partitions:

[1] BitLocker Drive 2.0 TB disk5s1 🔒 (not mounted)
    Device : /dev/disk5s1
    Size   : 2.0 TB
    Status : Encrypted - password likely required

Select partition number to mount (or 'q' to quit): 1
Selected: BitLocker Drive 2.0 TB disk5s1
Status: Encrypted - password likely required

🔒 This partition is encrypted.

Enter password or recovery key: ••••••••
Save this password to macOS Keychain? (y/n): y
✓ Password saved to Keychain.

→ Mounting /dev/disk5s1...
✓ Mounted successfully!
```

### Mount with Saved Password

```bash
$ sudo drive-mount

[1] BitLocker Drive 2.0 TB disk5s1 🔒 (not mounted)

Select partition number to mount (or 'q' to quit): 1
Selected: BitLocker Drive 2.0 TB disk5s1

✓ Using saved Keychain password.
🔒 This partition is encrypted.

→ Mounting /dev/disk5s1...
✓ Mounted successfully!
```

### Unmount and Switch Drives

```bash
$ sudo drive-mount

[1] Drive A ⭘ (not mounted)
[2] Drive B 🔗 (mounted at /Volumes/DriveB)

Select partition number to mount (or 'q' to quit): 1

⚠ This partition is already mounted at /Volumes/DriveB.

Unmount it first? (y/n): y
→ Unmounting...
✓ Unmounted successfully.

Run the script again to mount a drive.
```

## How It Works

1. **Dependency Check**: Verifies all required commands are available
2. **Privilege Escalation**: Automatically escalates to root if needed
3. **Drive Scanning**: Uses `anylinuxfs list` to detect external partitions
4. **Partition Filtering**: Removes system/helper partitions
5. **Status Detection**: Checks mount status via `anylinuxfs status`
6. **Encryption Detection**: Analyzes partition content for encryption
7. **Password Management**: Uses macOS Keychain for secure password storage
8. **Mount Operation**: Executes mount via `anylinuxfs` with optional password

## Password Storage

Passwords are stored in macOS Keychain with:
- **Service**: `anylinuxfs-drive-mounter`
- **Account**: `drivepass:<PARTITION-UUID>`

This ensures passwords are:
- Encrypted by macOS Keychain
- Specific to each partition (by UUID)
- Never stored in plain text
- Compatible with other tools that access the same Keychain service

### Retrieve Saved Password

To see your saved passwords:
```bash
security find-generic-password -s "anylinuxfs-drive-mounter" -g
```

### Delete Specific Password

Use the script's built-in `forget` command or manually:
```bash
security delete-generic-password -s "anylinuxfs-drive-mounter" -a "drivepass:<UUID>"
```

## Troubleshooting

### "Mount failed" error

**Possible causes:**
- Drive is already mounted via another method
- Wrong password (if encrypted)
- `anylinuxfs` not installed
- Insufficient permissions

**Solutions:**
- Check `./drive-mount status`
- Verify `anylinuxfs list` shows the drive
- Run with `sudo`
- Reinstall `anylinuxfs`

### Script says drive is not mounted when it is

The script uses `anylinuxfs status` to check mounts. If this reports incorrectly:
```bash
# Check manually
anylinuxfs status

# Or check system mount table
mount | grep -i anylinux
```

### "Another instance is already running" error

Only one `anylinuxfs` mount can be active at a time. The script handles this automatically:
```bash
# Manually unmount if stuck
sudo anylinuxfs unmount

# Or force unmount via diskutil
sudo diskutil unmount /Volumes/MountName
```

### Keychain password not being used

Ensure:
1. You saved the password when prompted
2. You're running the script as the same user who saved it
3. Keychain is unlocked

Check if password is saved:
```bash
security find-generic-password -s "anylinuxfs-drive-mounter"
```

### Permission Denied

The script automatically uses `sudo` if needed:
```bash
# This works fine
./drive-mount

# Or explicitly run with sudo
sudo ./drive-mount
```

## Notes

- This script uses `anylinuxfs` mount semantics without `--nfs-export-opts` or `-n noowners` to preserve correct write behavior
- Only external physical drives are displayed (internal drives are filtered)
- System partitions are automatically hidden
- Passwords are stored per-partition using UUID as identifier

## Contributing

Contributions are welcome! Please:
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit your changes (`git commit -am 'Add improvement'`)
4. Push to the branch (`git push origin feature/improvement`)
5. Open a Pull Request

## License

MIT License - See LICENSE file for details

## Support

For issues, questions, or suggestions:
- Open an issue on GitHub
- Check existing issues for similar problems
- Run `./drive-mount help` for command info

## Safety & Security

- This script requires `sudo` for mount operations
- Passwords are stored in macOS Keychain (system-level encryption)
- No passwords are logged or stored in plain text files
- Review the script before running: `cat /usr/local/bin/drive-mount`

---

**Created for**: macOS users who need to work with encrypted external drives  
**Built with**: Bash, anylinuxfs, macOS Keychain  
**Tested on**: macOS 10.15+
