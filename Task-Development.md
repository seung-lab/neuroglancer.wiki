# Hello world task

The following snippet will show you how to create the simplest of the tasks.
```python
from neuroglancer.pipeline.taskqueue import TaskQueue, RegisteredTask

class ExampleTask(RegisteredTask)
    def __init__(self, message):
        super(Example, self).__init__(message)
        self.message = message

    def execute(self):
        print (self.message)

if __name__ == '__main__':
    queue = TaskQueue()
    task = ExampleTask("Hello World")
    queue.insert(task)
```


