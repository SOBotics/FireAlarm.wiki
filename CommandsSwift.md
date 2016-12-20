Here are the commands available in the Swift version:

#Utilities

- `help` links to this page

- `say ...` repeats whatever you asked it to say

- `running commands` lists the currently running commands

- `stop`, `halt`, `shutdown`, or `shut down` stops the bot

- `reboot` or `restart` stops and then starts the bot

- `kill` crashes the bot

- `update` downloads the bot's source, compiles it, and reboots if a newer version is available on GitHub.  You can force an update even if no new version is available by running `update force`.

- `alive`, `status`, or `version` displays a status message.

#Reports

- `check post` runs a post through the filter

- `notify`, `opt in`, or `opt-in` will ping you for reports.  The notifications can be customized:

    - `notify tags <tags>`, `opt in tags <tags>`, or `opt-in tags <tags>` will ping you you for reports tagged `<tags>`.## 

    - `notify <reason>` will notify you of questions which were reported for `<reason>`.  The available reasons are `misleading links` (which are links like [https://github.com/NobodyNada/FireAlarm](//youtube.com/watch?v=dQw4w9WgXcQ) and `username` (which will notify you for blacklisted usernames).

- `opt out` or `opt-out` will disable notifications for the specified reasons or tags, or all notifications if none are specified.  It's syntax is the same as that of `notify`.

- `notified`, `opted in` or several other variants will tell you if you have opted in and to which tags.