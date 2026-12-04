# shred

`shred` - overwrite a file to hide its contents, and optionally delete it

## Basic usage
```bash
$ cat file.txt
abc

# overwrite file (no delete)
$ shred file.txt
$ cat file.txt
<junk data>

# Use -u to delete a file instead of overwrite
$ shred -u file.txt
```
