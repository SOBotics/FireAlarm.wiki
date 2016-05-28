#Post Commands

 - `tp`/`t`: Respond to any report of the bot saying that the question reported needs to be closed.

 - `fp`/`f`: Respond to any report of the bot saying that the question reported does not need to be closed.

 - `tpr`: Same as `tp`, just that this replies back to the user confirming that the feedback is recorded.

 - `fpr`: Same as `fp`, just that this replies back to the user confirming that the feedback is recorded.

 - `check post <post id>`: This checks if the post provided is matching the filters. If it is, it is reported. If it doesn't, the bot replies to the user saying that it doesn't match the filters.

 - `post info <post id>`: This checks if a post with the id was reported in the last 100 reports.


#Statistical Commands

 - `running commands`: This prints the list of all the running commands.

 - `stats <number>`: This prints the number of True Positives, False Positives and Unconfirmed reports in the number of reports specified. Note that you cannot specify to search for more than 100 reports.

 - `recent/latest reports <number>`: This prints the number of latest reports specified in details. Note that the max number you can specify is 10.


#Help and Other commands

 - `stop`: Saves the bot's data and stops the bot.

 - `kill`: Immediately stops the bot without saving anything.

 - `reboot`: Saves data and reboots the bot.

 - `help`: Gives a short description of the bot.

 - `alive`: Checks if the bot is alive. 

 - `commands`/`command`: Links to this page.


---

#Other Notes

 - All the command are **NOT** case sensitive. 

 - Whenever you respond to a report using `tp` or `fp`, the feedback gets registered, and the filter auto improves itself using the feedback. So do not play with them.