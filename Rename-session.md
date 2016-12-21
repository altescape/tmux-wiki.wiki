## From within tmux


__Short way:__ prefix, then dollar sign:

<kbd>Ctrl</kbd> + <kbd>B</kbd>, <kbd>$</kbd>

or

__Long way:__ prefix, then colon:

<kbd>Ctrl</kbd> + <kbd>B</kbd>, <kbd>:</kbd>

Then type this command at the prompt:

    rename-session [-t current-name] [new-name]

If the current session name (`-t current-name`) is not specified, the currently attached session will be renamed.

By default the session name will be in brackets in the lower left corner of tmux. You can list all sessions and switch between them with:

<kbd>Ctrl</kbd> + <kbd>B</kbd>, <kbd>s</kbd>

From shell prompt
-
You can rename tmux sessions with

    tmux rename-session [-t current-name] [new-name]

To find your session names, do `tmux list-sessions` -- it will be in the left-most column.

If the current session name (`-t current-name`) is not specified, the most recently used session will be renamed.