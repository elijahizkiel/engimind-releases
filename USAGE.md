# Getting started with EngiMind

Run the following commands in a terminal after installation. On Windows, use `.\engimind.exe` in the executable directory if EngiMind is outside your PATH.

```text
engimind --help
engimind doctor
engimind provider list
engimind provider status
```

These commands do not require provider credentials. The doctor command reports locally detected tools. Missing optional applications only affect the workflows that use them.

## Create a local project

From a directory where you can create files, run these commands.

```text
mkdir example
engimind project create "Example" --workspace example
engimind project list
```

Projects are stored in a local SQLite database. Supply `--database PATH` before the command to use a different database.

## Optional AI providers

Set ENGIMIND_PROVIDER to gemini, openrouter or groq and ENGIMIND_MODEL to a compatible model ID. Set the corresponding GEMINI_API_KEY, OPENROUTER_API_KEY or GROQ_API_KEY in your environment. Never post keys in issues or documentation.

The command `engimind provider test` sends a synthetic prompt to the configured provider and may incur charges. Only share project data with providers you trust. Check engineering conclusions independently before using them in a design.
