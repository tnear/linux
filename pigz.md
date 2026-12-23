# pigz

`pigz` - (parallel implementation of gzip) compress or expand files

See also: [`gzip`](gzip.md), [`unpigz`](unpigz.md)

## Introduction
`pigz` is gzip compression that uses multiple CPU cores. It splits a large file into chunks, compresses several chunks at once, and writes a standard `.gz` file that `gzip` can read.

## Example
```bash
echo "hello pigz" > pigz-demo.txt

# Compress with up to 4 workers.
# This creates one file (not 4), pigz-demo.txt.gz
pigz -p 4 pigz-demo.txt

# Restore pigz-demo.txt. Note: unpigz is single-threaded
unpigz pigz-demo.txt.gz

cat pigz-demo.txt        # hello pigz
```
