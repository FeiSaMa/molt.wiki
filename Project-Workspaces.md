# Project Workspaces

A project workspace groups the local files that define an agent job, such as
prompts, settings, and tool descriptions. Save them as a version before the job
starts, then export one immutable view for that run.

## Typical workflow

1. Declare managed relative paths in the project configuration.
2. Use `molt project --config project.json begin` to get an edit directory.
3. Edit the files and save them with a human-readable reason.
4. At job startup, call `molt project --config project.json read-tree` once.
5. Pass the returned `tree` to the job and store the returned `snapshot` with
   the job result. Keep reading from that tree throughout the run.

The snapshot and exported tree identify the inputs used by the job even if the
active workspace changes later. A rollback only changes the active local
version. Jobs already using an exported tree can keep reading it.

## Runnable example

Use the [project workspace quickstart](https://github.com/FeiSaMa/molt/blob/main/docs/operations/project-quickstart.md)
to run a synthetic two-file example. It demonstrates two jobs reading
different pinned versions and shows the saved reason in the audit output.

The [project CLI guide](https://github.com/FeiSaMa/molt/blob/main/docs/operations/version-cli.md)
covers configuration, save conflicts, request recovery, Node.js readers, and
OpenCode launch options.
