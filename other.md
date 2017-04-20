# fifo

Creating a fifo (first in first out) for your IRC socket:

```python
import zirc
import zirc.fifo

class Bot(zirc.Client):
    zirc.fifo.fifo(self.send, "fifo")
```