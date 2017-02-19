# The Quick "get-the-hang-of-it" Guide

### Write to the console
Displaying things on the window, three methods must be used, namely:

0. `clear()`
0. `write(x,y, args...)`
0. `print()`

To give an example of a very basic application:

```d
import scone;

void main()
{
    while(true)
    {
        window.clear();
        window.write(0,5, "hello", ' ', "world", 1);
        window.print();
    }
}
```

This simple application will first clear the screen of any previous writes. This will clear all *artifacts* left behind. Secondly, it writes some arguments to a "buffer". Thirdly it prints everything to the window.

Now you should have basic knowledge of how an application might look like. **Kudos to you 👍**

**Notes**
- It is very important to understand that nothing gets written to the window until `print()` is called. Neither `clear()` or `write(x,y,args...)` affect the windo until `print()`. This is due to the program only changing the cells which have been modified since the last `print()` call.
- This program will run forever, and the only way to exit is by force-quitting the application. This is **NOT** recommended, as the console/terminal might stay in an unusable state.