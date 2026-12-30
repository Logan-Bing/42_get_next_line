*This project has been created as part of the 42 curriculum by llugez*

# get_next_line

A C function that reads a file descriptor one line at a time.

```c
char	*get_next_line(int fd);
```

It returns the next line, including its `\n` if there is one, or `NULL` at the end of the file or on error. The caller must free each returned line.

## How it works

The function reads `BUFFER_SIZE` bytes at a time and appends them to a static buffer until it finds a newline. It returns that line and keeps the rest for the next call.

There is a single static buffer, so finish reading one file descriptor before switching to another.

## Usage

```c
#include "get_next_line.h"

int	main(void)
{
	int		fd;
	char	*line;

	fd = open("file.txt", O_RDONLY);
	while ((line = get_next_line(fd)) != NULL)
	{
		printf("%s", line);
		free(line);
	}
	close(fd);
	return (0);
}
```

`BUFFER_SIZE` defaults to 42 and can be set at compile time:

```bash
cc -D BUFFER_SIZE=1024 main.c get_next_line.c get_next_line_utils.c
```
