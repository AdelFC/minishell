# minishell

School 42 project · C · 2025

A small Unix shell written from scratch in C, modeled on bash.

![minishell demo](docs/demo.gif)

## What it does

- Runs commands found through `PATH`, chains them with pipes, and redirects input and output with `<`, `>`, `>>` and here-documents (`<<`).
- Expands environment variables and `$?`, following bash's rules for single and double quotes.
- Implements seven built-ins: `echo`, `cd`, `pwd`, `export`, `unset`, `env` and `exit`.
- Handles `Ctrl+C`, `Ctrl+D` and `Ctrl+\` at the prompt, and reports syntax errors and exit statuses.

## Run it

Requires Linux, `cc`, `make` and the readline development library (`libreadline-dev`).

    make
    ./minishell

## Team

Built by two people at School 42, with [battistearnd](https://github.com/battistearnd).
