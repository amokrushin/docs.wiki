Copy files from remote host

```
scp -r -i [KEY_PATH] -P [PORT] [USER]@[HOST]:[SOURCE_PATH] [DEST_PATH]
```

To copy all from Local Location to Remote Location (Upload)
```
scp -r [LOCAL_SOURCE_DIR] username@hostname:[REMOTE_DESTINATION_DIR]
```

To copy all from Remote Location to Local Location (Download)
```
scp -r username@hostname:[REMOTE_SOURCE_DIR] [LOCAL_DESTINATION_DIR]
```

Fix WARNING: UNPROTECTED PRIVATE KEY FILE!

```
chmod 600 ~/private.key
```

[Tar dir](https://unix.stackexchange.com/a/197137)

```
tar -cf [FILE_NAME].tar [DIR]
tar -xf [FILE_NAME].tar -C [DIR]
```