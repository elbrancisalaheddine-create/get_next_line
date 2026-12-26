*This project has been created as part of the 42 curriculum by sel-bran.*

# get_next_line

## Description

`get_next_line()` is a C function from the 42 curriculum that reads a file descriptor
and returns one line per call, until the end of the file or an error is reached.

```c
char	*get_next_line(int fd);
```

Each returned line is a newly allocated, NUL-terminated string that includes its
terminating `\n`, except for the last line of a file that does not end with a newline.
Repeated calls on the same descriptor resume exactly where the previous call stopped,
so the caller can loop over a file (or standard input) one line at a time without
knowing the file size or the line lengths in advance.

The mandatory part uses a single `static` pointer to preserve the unread remainder
between calls and relies only on `read`, `malloc`, and `free`. The bonus part extends
the same design to handle several file descriptors simultaneously with only one
static variable.

## Instructions

### Compilation

All source files live at the root of the repository. Compile with `cc`, the 42 flags,
and a `BUFFER_SIZE` defining how many bytes each `read()` call requests:

```bash
# Mandatory part
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c test.c -o test

# Bonus part (multiple file descriptors)
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line_bonus.c get_next_line_utils_bonus.c test.c -o test
```

`BUFFER_SIZE` can be changed by the evaluator (for example `1`, `42`, `9999`, or
`10000000`). When the flag is omitted, `get_next_line.h` and `get_next_line_bonus.h`
default to `42`. A `BUFFER_SIZE <= 0` makes `get_next_line()` return `NULL`.
No Makefile is required by the subject; compilation is performed directly with `cc`.

### Usage example

```c
#include <fcntl.h>
#include <stdio.h>
#include <stdlib.h>
#include "get_next_line.h"

int	main(void)
{
	int		fd;
	char	*line;

	fd = open("example.txt", O_RDONLY);
	if (fd < 0)
		return (1);
	while ((line = get_next_line(fd)) != NULL)
	{
		printf("%s", line);
		free(line);
	}
	close(fd);
	return (0);
}
```

The same loop works with `fd = 0` (standard input). With the bonus files, calling
`get_next_line()` alternately on several open descriptors keeps each descriptor's
reading state independent.

### Files

| Mandatory | Bonus |
| --- | --- |
| `get_next_line.c` | `get_next_line_bonus.c` |
| `get_next_line_utils.c` | `get_next_line_utils_bonus.c` |
| `get_next_line.h` | `get_next_line_bonus.h` |

Forbidden: `lseek()`, global variables, and `libft`. Only `read()`, `malloc()`, and
`free()` are used as external functions.

## Algorithm and technical choices

### Data structure: a static "stash"

The function keeps the bytes read ahead of the current line in a heap-allocated,
NUL-terminated string owned by a `static` variable:

- Mandatory: `static char *str;` — one stash for all calls.
- Bonus: `static char *str[FD_MAX];` (with `FD_MAX` = 1024) — one stash per file
  descriptor, still a **single static variable**, as required by the bonus.

A local buffer of `BUFFER_SIZE + 1` bytes is allocated on the heap for each call and
freed before returning. Because the buffer is allocated dynamically rather than on
the stack, very large `BUFFER_SIZE` values such as `10000000` do not overflow the
stack, while `BUFFER_SIZE = 1` and `BUFFER_SIZE = 9999` work identically.

### Reading only what is needed

1. `get_next_line()` validates `fd` (and `BUFFER_SIZE`, plus `fd < FD_MAX` in bonus)
   and allocates the temporary read buffer.
2. `read_from_fd()` calls `read(fd, buffer, BUFFER_SIZE)`, NUL-terminates the bytes
   received (`buffer[nbytes] = '\0'`), and appends them to the stash via
   `append_buffer()` / `ft_strjoin()` while freeing the previous stash.
3. As soon as `ft_strchr(stash, '\n')` finds a newline, the loop stops: **no further
   bytes are read** from the descriptor. This is essential because another process
   or the caller may read from the same descriptor afterwards, and the subject
   requires reading as little as possible per call.
4. If `read()` returns `0` (EOF) or `< 0` (error), reading stops. On error, the stash
   is freed and set to `NULL` so subsequent calls cannot reuse stale data.
5. `l9a_newline()` walks the stash up to the first `\n` (or `\0`) and splits it:
   - It duplicates the bytes after the newline into the new stash; if that remainder
     is empty, the duplicate is freed and the stash becomes `NULL`.
   - It writes `'\0'` at `line[i + 1]` to terminate the returned line while keeping
     the `'\n'` in it.
   - If no `\n` was found, it returns `NULL`: the whole stash is handed to the caller
     as the final line, and the next call will get `NULL` at EOF.
6. The temporary read buffer is always freed before returning.

### Justification

- **Static stash + minimal reads** is the only way to satisfy both repeated-call
  continuity and "stop at the first newline": `lseek()` is forbidden, so we cannot
  rewind a descriptor, and reading the whole file at once would violate the
  "read as little as possible" requirement and break on streaming input such as pipes
  or stdin.
- **A single contiguous string for the stash** keeps state management simple and
  makes the split at `\n` an O(n) scan plus one `ft_strdup()`; each call returns
  exactly the line (including `\n` when present) and leaves only the unread suffix.
- **Explicit ownership rules** (`append_buffer()` frees the old stash only after a
  successful join; `read_from_fd()` clears `*str` whenever it frees it) prevent
  leaks, use-after-free, and double-free on `malloc()` failure or `read()` error.
- **Helper functions in `get_next_line_utils.c`** (`ft_strlen`, `ft_strdup`,
  `ft_strjoin`, `ft_strchr`) implement the small string operations needed without
  `libft`, keeping all files within the 42 Norm (at most 25 lines per function,
  at most 5 functions per file, no forbidden constructs).
- **Bonus array indexed by `fd`** gives O(1) independent state per descriptor with
  one static variable and no global state.

### Complexity

For a line of length `L`, the stash is joined and scanned at most once per `read()`
chunk that does not yet contain `\n`, giving O(L) time and O(L) memory for the
returned line plus at most `BUFFER_SIZE` bytes for the temporary buffer.

## Bonus part

The bonus files (`get_next_line_bonus.c`, `get_next_line_utils_bonus.c`,
`get_next_line_bonus.h`) implement both bonus requirements:

- **Only one static variable**: `static char *str[FD_MAX];`.
- **Multiple file descriptors**: reading interleaved from descriptors 3, 4, 5, then
  3 again, etc., preserves each descriptor's remainder independently.

`FD_MAX` defaults to `1024` and can be overridden with `-D FD_MAX=...`.

## Testing

Useful cases to check during a defence (with several `BUFFER_SIZE` values such as
`1`, `3`, `42`, `9999`, `10000000`, and with `-fsanitize=address`):

- Empty file, file with a single line, file with/without a trailing `\n`.
- Line length smaller than, equal to, and much larger than `BUFFER_SIZE`.
- Multiple consecutive empty lines (`\n\n\n`).
- Reading from standard input (piped or interactive), pipes, and multiple fds (bonus).
- Invalid `fd` (`-1`), `BUFFER_SIZE=0` or negative, and `read()` errors (e.g. a
  directory descriptor).

## Resources

- `en.subject.pdf` — the 42 Get Next Line subject in this repository.
- `man 2 read` / [Linux `read(2)` manual](https://man7.org/linux/man-pages/man2/read.2.html) — semantics of `read()`, return values, and EOF.
- [POSIX `read` specification](https://pubs.opengroup.org/onlinepubs/9799919799/functions/read.html) — portable file descriptor reading rules.
- [C static storage duration](https://en.cppreference.com/w/c/language/storage_duration) — how `static` variables persist between function calls.
- 42 Norm and intranet documentation on C formatting, memory management, and `get_next_line`.

### AI usage

AI was used as a review and documentation aid on this project, specifically to:

- cross-check the sources against the subject's mandatory, bonus, and README sections;
- identify and fix a double-free / memory-leak on error paths (`malloc()` failure and
  `read()` error) in `get_next_line.c`, `get_next_line_bonus.c`,
  `get_next_line_utils.c`, and `get_next_line_utils_bonus.c`, and adjust the helpers
  to stay within the 42 Norm;
- compile and test the implementation with `-Wall -Wextra -Werror`, AddressSanitizer,
  and several `BUFFER_SIZE` values;
- write this README (description, instructions, algorithm explanation, and resources).

The original design and implementation of the reading algorithm were written by
sel-bran;
