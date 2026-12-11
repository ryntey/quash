# quash
operating systems project #1

**Author: Lauryn Allotey





## Overview

Quash is a small UNIX command shell written in C. It shows the current working

directory as its prompt, runs built-in commands, starts other programs with

`fork()`/`execvp()`, runs jobs in the background, handles Ctrl-C without

quitting, kills foreground jobs that run longer than 10 seconds, and supports

I/O redirection (`<`, `>`) and pipes (`|`). In addition to this , features were added to align with the

 extra credit (Task 6).



# Building and running

    gcc -Wall -o shell shell.c

    ./shell



# Program structure

The shell is one file, `shell.c`, split into small functions:



Functions and their purpose



`main` : Read–parse–run loop 

 `update_prompt` : Builds the `<cwd>> ` prompt with `getcwd()` 

 `tokenize` : Splits the line into tokens, handles quotes and `$VAR` 

 `parse_pipeline` : Splits tokens into pipeline stages and picks out `<`/`>` files 

 `run_builtin` : Runs `cd`, `pwd`, `echo`, `env`, `setenv`, `exit` commands

 `run_pipeline` : Forks children, connects pipes, sets up redirection, and then waits 

`apply_redirections` : Uses `open()` + `dup2()` in the child 

`sigint_handler`, `sigalrm_handler` : Ctrl-C handling and the 10-second timer 

`reap_background` : Collects finished background jobs so they don't become zombies 



# Design choices



1. Prompt (Task 1)

Before each prompt the shell calls `getcwd()` and stores `"<cwd>> "` in the

`prompt` buffer. Because this happens every time through the loop, the prompt

changes right after `cd`. The prompt is kept in a global so the SIGINT handler

can reprint it.



2. Tokenizing

I wrote my own tokenizer instead of using `strtok()`, because `strtok()` cannot

handle quotes. With `strtok()`, `grep "this"` would pass `"this"` with the

quote marks still on it, and grep would search for the quotes. Instead, this tokenizer does the following:

- splits on spaces and tabs;

- always treats `|`, `<`, `>` and `&` as their own tokens, so `ls>out` works

  the same as `ls > out`;

- removes single and double quotes and keeps the text between them as one

  argument;

- replaces any unquoted token that starts with `$` with `getenv(name)`  because this happens 

during tokenizing, variables work with every command (`echo $HOME`, `cd $HOME`, `setenv x 

$PATH`). An unset variable turns to nothing (same as Bash)



Tokens are copied into a static buffer (`token_buf`), so the expanded values have

somewhere to live without `malloc`/`free`.



3. Built-in commands

Built-ins have to run inside the shell process., i.e., if `cd` ran

in a child, only the child's directory would change. `run_builtin()` checks the

first token and returns `true` if it handled the command:

- **cd** — `chdir(arg)`, or `$HOME` if no argument; prints an error with `perror`.

- **pwd** — prints `getcwd()`.

- **echo** — prints the arguments separated by single spaces (variables are

  already expanded).

- **env** — with no arguments, walks `extern char **environ` until NULL and

  prints each `name=value`. With a name (`env greeting`), prints just that

  value.

- **setenv** — accepts both `setenv name=value` (as in the assignment example)

  and `setenv name value`, and calls `setenv(name, value, 1)`.

- **exit** — flushes output and exits.



If a built-in is used in a pipeline or with redirection (`echo hi > f`), it runs

in the forked child so its output goes to the right place.



4. Running programs 

If the command is not built-in, the shell calls `fork()`. The child then resets its

signal handlers to the defaults and calls `execvp()`, which then searches `PATH`. If

`execvp()` returns, it failed, so the child prints `execvp() failed: No such file or directory` / `An error 

occurred.` and calls `exit(1)`. The parent waits with `waitpid()` for the specific child.



5. Background jobs (Task 3)

If the last token is `&`, it’s removed and the job is marked as background. The

parent doesn’t wait and goes straight back to the prompt. Background children:

- are put in their own process group with `setpgid()`, so a Ctrl-C typed at the

  terminal does not kill them;

- have stdin redirected from `/dev/null`, so they can't take input meant for

  the shell.

At the top of every loop the shell calls `waitpid(-1, ..., WNOHANG)` to clean up

finished background children so they don't stay around as zombies.



6. Signal handling (Task 4)

The shell installs a SIGINT handler with `sigaction()` and `SA_RESTART`, so

`fgets()` and `waitpid()` are restarted rather than failing. Foreground children

stay in the shell's process group, so when the user presses Ctrl-C the terminal

sends SIGINT to the child directly, and the child dies because it reset SIGINT

to the default action. The shell's handler catches the same signal and just

returns, so the shell keeps running. If no job is running, the handler prints a

newline and prompt.



I didn’t give foreground jobs their own process group. A job outside the

terminal's foreground group gets SIGTTIN when it reads from the terminal, which

would break interactive programs like `more` and `cat`.



7. Timer for long-running processes (Task 5)

Before waiting on a foreground job the shell calls `alarm(10)` and stores the

job's PIDs in `fg_pids`. If the alarm goes off, `sigalrm_handler` sends

`SIGKILL` to each PID with `kill()` and sets a flag. `waitpid()` then returns,

the shell cancels the alarm with `alarm(0)`, and if the flag is set it prints

`Process exceeded 10 seconds and was terminated.` If the job finishes before 10

seconds, `alarm(0)` cancels the timer and the prompt comes back immediately.

Background jobs are never timed.



8. I/O redirection and pipes (EC)

`parse_pipeline()` splits the tokens at each `|` into an array of `command_t`

structs, each with its own `argv`, `in_file` and `out_file`. `run_pipeline()`

then forks one child per stage:

- For every stage except the last, it creates a `pipe()`. The child `dup2()`s

  the write end onto stdout, and the next child `dup2()`s the previous read end

  onto stdin.

- The parent closes its copies of the pipe ends right away. Otherwise the

  reader would never see end-of-file and the pipeline would hang.

- `<` opens the file read-only and `dup2()`s it onto stdin; `>` opens it with

  `O_WRONLY|O_CREAT|O_TRUNC` (mode 0644) and `dup2()`s it onto stdout.

  Redirection is applied after the pipe setup, so a `>` on the last stage wins.

- The shell waits for every stage, and the 10-second timer covers the whole

  pipeline.



Pipelines of any length are supported (up to 16 stages), i.e.: 

`cat testData | grep this | wc -l`.



Error handling

- `perror()` is used only after system calls that set `errno` (`chdir`,

  `getcwd`, `fork`, `pipe`, `open`, `execvp`, `waitpid`, `setenv`).

- Syntax errors like`| ls`, `ls >` or `ls | | wc` print a message and then return

  to the prompt without forking.

- `assert(argc > 0)` in `run_builtin` documents the rule that a command always

  has at least one token.

- Ctrl-D (EOF) exits the shell with no issue.



Testing

I compared the output with `ref_shell` with the assignment’s example:



    echo hello world

    cd testDir1 / pwd / cd ..

    setenv greeting=hello ; echo $greeting $HOME ; env greeting ; env

    ls ; ls -l ; cp shell.c shell2.c ; abc   (error message)

    sleep 5 &              (returns to the prompt right away)

    sleep 30               (killed after 10 seconds)

    sleep 30 + Ctrl-C      (shell stays running)

    cat shell.c > outputfile ; more < shell.c ; cat testData | grep "this"



Limitations

- No job control (`jobs`, `fg`, `bg`, Ctrl-Z).

- No `>>` (append), `2>` or `&&`/`||`.

- `$VAR` is only expanded when it is a whole token (`$HOME` works,

  `x$HOME` does not).
