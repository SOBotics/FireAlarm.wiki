**Fire Alarm** has a variety of modes. Few of them are:

 - Reporting enable/disable

 - Posting messages enable/disable

 - Keyword Filter enable/disable

 - Length Filter enable/disable

**Changing modes**

To change modes, you need to use the `mode` command followed by few arguments.

The first argument will specify **enable** or **disable**. The second argument will specify the group, and the third argument is optional and will be used only if the group specified is `filter`.

You can specify the following groups: `filter`, `report` or `message`.

You can specify the following optional items: `keyword` or `length`.

You can specify the following first arguments: `enable` or `disable`.

For example, let's say you want to disable the keyword filter. Here is what command you will run:

    @FireAlarm mode disable filter keyword

and then the keyword filter will be disabled till you reboot the bot or manually enable it.

**Checking the current mode**

To check the current mode, you need to use the command

    @FireAlarm check mode

which will print out the current mode of the bot.

---

#Other Notes

 - The modes can be change only by **Bot Owners**.

 - Everytime the bot will be rebooted, all the modes will automatically be enabled.