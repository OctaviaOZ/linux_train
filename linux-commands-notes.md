# Linux Commands & Tricks Reference

## File inspection

- `wc -l/-w/-c/-m file` - lines/words/bytes/chars. `-c` vs `-m` mismatch reveals multibyte UTF-8 in the file.
- `file filename` - identify type (compression format, encoding, etc). Run before blindly piping into gunzip/bunzip2/tar.
- `od -An -tx1 file | grep -o '[89a-f][0-9a-f]'` - dump hex bytes, filter for high-bit (0x80-0xFF) bytes to spot non-ASCII sequences.

## Tricky filenames / permissions

- `cat -- '-weird-name'` - `--` stops flag parsing; everything after is a filename. Needed for names starting with `-`.
- `cat -- -` - read a file literally named `-` (not stdin).
- `chmod +r file` / `chmod 600 file` - fix permission errors on owned files; `600` specifically for private keys (SSH refuses keys that are too open).

## Search and filtering

- `find . -type f -size 1033c` - exact size match. `c`=bytes, `k`=KB; `+`/`-` prefix for greater/less than.
- `find / -user X -group Y -size Nc 2>/dev/null` - search whole filesystem by owner/group/size; redirect permission-denied noise.
- `grep error file | sort | uniq -c | sort -nr` - frequency count. `sort` is required before `uniq -c` since it only catches *consecutive* duplicates.
- `sort file | uniq -u` - print lines that occur exactly once.
- `strings file | grep '^pattern'` - extract printable text from a binary, filter by prefix.

## Encoding

- `base64 -d file` - decode base64.
- `tr 'a-zA-Z' 'n-za-mN-ZA-M' < file` - ROT13 decode. Self-inverse (apply twice = original).

## Decompression chains

Loop pattern for nested/repeated compression: `file data` → identify format → decompress → repeat until readable.

- `xxd -r hexdump.txt out.bin` - reverse a hexdump back to binary.
- `gunzip` / `zcat` for gzip. If you get "unknown suffix", rename to `.gz` first (`mv file file.gz`) or use `zcat` which ignores the extension.
- `bunzip2` for bzip2, same rename trick if needed.
- `tar -xf file` for tar archives.
- `mktemp -d` - safe scratch directory under `/tmp` for this kind of work.

## Networking

- `nc host port` - plaintext TCP, interactive or piped (`cat data | nc host port`).
- `nc -zv host start-end` - port scan a range (`-z` = no data, just test open).
- Bash-only port scan (no `nc` needed): `/dev/tcp/HOST/PORT` is a bash built-in pseudo-device.
  ```bash
  for p in $(seq A B); do timeout 1 bash -c "echo >/dev/tcp/127.0.0.1/$p" 2>/dev/null && echo "$p open"; done
  ```
- `openssl s_client -connect host:port` - TLS-wrapped nc. Prefer running it **interactively** over piping input; TLS 1.3 post-handshake messages (KEYUPDATE, session tickets) can race a piped/closed stdin and truncate the response before you see it.
- Distinguishing TLS vs plaintext ports: a TLS handshake against a plaintext service throws `unexpected message` / `Verify return code: 0`. A real TLS port returns full cert info and a normal verify code (e.g. `18` for self-signed).

## Diffing and hashing

- `diff file1 file2` - show exact changed lines between two versions.
- `echo "string" | md5sum | cut -d ' ' -f 1` - hash a string. Useful when a script derives a filename/path from a hash of known input (e.g. `whoami` output).

## Brute forcing

- `seq -w 0000 9999` - zero-padded sequence for PIN/code brute-forcing.
- Persistent-connection pattern (avoid reconnecting per attempt):
  ```bash
  generate_attempts | nc host port | grep -v "known-failure-string"
  ```

## Restricted shells and remote execution

- `ssh user@host command` - run one command over SSH without spawning the remote login shell. Bypasses custom/restricted shells that hijack or kill the session on login.
- Setuid binaries: run with no args first to see usage. They execute with the **owner's** privileges regardless of who calls them, that's the entire point of setuid.

**Breaking out of a shell that `exec`s a pager on login:**

1. Shrink the terminal so content overflows one screen (pager only pauses if it must). Resize the actual window; `stty rows/cols` alone is often silently overridden by the terminal emulator, a direct resize (mouse drag, or escape sequence `printf '\e[8;ROWS;COLSt'`) is more reliable.
2. When the pager pauses, press `v` to open the current file in vi/vim. The pager spawns vim as a **child process** rather than `exec`ing it.
3. In vim: `:set shell=/bin/bash` then `:shell` to spawn a real shell as a child of vim.

Core concept: `exec` *replaces* the current process, so exiting it kills your session. A normal child spawn lets you fall back to the parent on exit. The trick is finding the first link in the chain that forks instead of execs.

For shells that transform your input before running it (e.g. force-uppercase everything): look for syntax that isn't literal text, like `$0` (a variable expansion), since transforms applied to your keystrokes don't touch what the expansion resolves to.

## Git

- `git clone ssh://user@host:port/path/to/repo` - clone over SSH with a custom port.

Secrets are often not in current file content:

- `git log` / `git log -p` - history and diffs; catches values later redacted in a subsequent commit.
- `git branch -a` - all branches, including remotes.
- `git tag` - tags can point to commits unreachable from any branch.
- `git log --all --oneline --graph` - full picture across all refs at once.
- `git show-ref` - raw list of every ref (branches, tags, HEAD).
- `git checkout <branch|tag>` - switch to inspect.
- `git show <tag>` / `git cat-file -p <tag>` - inspect what a tag points to directly.
- `.gitignore` blocking a needed file: `git add -f file` forces the add despite ignore rules.
- `git commit -m "msg"` / `git push origin branch` - standard write-back.
