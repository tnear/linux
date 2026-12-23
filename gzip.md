GZIP

`gzip` - compress or expand files

See also: [`gunzip`](gunzip.md), [`zcat`](zcat.md), [`tar`](tar.md), [`pigz`](pigz.md)

## Comparison with `zip`
See [`zip`](zip.md#comparison-with-gzip).

## Common flags
- `-k`: keep original file (default behavior is to delete the source file)
- `-v`: verbose. Shows percent compression
- `-#`: level of compression, ex: `-9`
- `-f`: force operation if file already exists
- `-l`: show statistics of archive

## Basic usage
```bash
# compress file.txt (keep source file using -k) into file.txt.gz
$ gzip -k file.txt
$ ll f.txt*
-rw-r--r-- 1 user user 54 Mar 25 16:17 f.txt
-rw-r--r-- 1 user user 36 Mar 25 16:17 f.txt.gz

# uncompress file (keep source file using -k)
$ gunzip -k file.txt.gz

# compress multiple files. This creates 3 .gz files (use TAR to create 1 file)
$ gzip -k file1 file2 file3
```

### Verbose metadata
Use `-l` flag.
```bash
$ gzip -l *.gz
 compressed  uncompressed    ratio   uncompressed_name
         34             8   -25.0%   a.txt
         94            81    18.5%   linux.txt
        128            89   -12.4%   (totals)
```
