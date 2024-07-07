# chunker-keep-old-chunks

## Setup

### /home/vscode/.config/rclone/rclone.conf

```ini
[tmp]
type = local
one_file_system = true

[chunked]
type = chunker
remote = tmp:/tmp/rclonefs
chunk_size = 1Mi
```

### Creating garbagefile

```bash
dd if=/dev/urandom of=garbagefile bs=10K count=3
truncate -s +16 garbagefile
```