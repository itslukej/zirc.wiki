If you wish to test your bot offline, you can use the TestCase class:

```python
from zirc.test import TestCase

class botTest(TestCase):
    def on_privmsg(self, event):
        self.reply(event, "Hi!")

bot = botTest()
log = """:user!~user@user/user PRIVMSG #zirc :Hey!
:user2!~user@user/user2 PRIVMSG #zirc :How are you?"""
bot.start(log)
```

Output:

```
Starting...
Parsed line ':user!~user@user/user PRIVMSG #zirc :Hey!'
Attempting to run on_privmsg
RESPONSE: 'PRIVMSG #zirc :Hi!'
 Parsed line ':user2!~user@user/user2 PRIVMSG #zirc :How are you?'
Attempting to run on_privmsg
RESPONSE: 'PRIVMSG #zirc :Hi!'
 Done!
```