The following are currently not supported when generating code with Python in Umple:
- Code injection
- Tracer
- await
- Anything that contains raw Java Code
- Anything with HTML Java Classes

Any Umple code that creates the following in Java:
- Extends Thread
- TimerTask
- synchronized
- Nested Message Class + Threading
- return nothing in a switch case