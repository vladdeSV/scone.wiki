# Input
Allow the user to interact with your program. This is easy!

#### Table of Content
* [Input](#getting-input)

## Getting input
To get input from the user, the method `getInputs()` needs to be called. This returns an array of the `InputEvent`s since the last call.

A input event has the following methods:

```d
SK key();
bool pressed();
bool hasControlKey(SCK ck);
SCK controlKey();
```

* `key()` returns the enum SK (which holds all available keys).
* `pressed()` returns true if the key is pressed, false if released.
* `hasControlKey(ck)` returns true if the current control keys are being held down.
* `controlKey()` returns the enum SCK, which holds all available control keys.

**WARNING, POSIX**:
POSIX has some limitations compared to Windows:
* Input is a bit unstable, and the same key press may return different keys depending on the operating systems. This can be resolved by putting a `input_sequences` file in the program directory. **TODO: more on this later**
* Only **key down** events will be recorded.
* Only the last control key pressed will be recorded.

To give an example of how input could be retrieved:

```d
import scone;
import std.stdio : writeln;

void main()
{
    bool run = true;

    while(run)
    {
        foreach(input; window.getInputs())
        {
            //NOTE: Without a ^C handler you cannot quit the program (unless you taskmanager or SIGKILL it)

            //^C (Ctrl + C) or Escape
            if(input.key == SK.c && input.hasControlKey(SCK.ctrl) || input.key == SK.escape)
            {
                run = false;
                break;
            }

            writeln(input.key, ", ", input.controlKey, ", ", input.pressed);
        }
    }
}
```

Now you know how to retrieve inputs from the user! **Great 👍**

**Notes**:
- For POSIX, keep to simple ASCII characters (`a-Z`, `0-9`) for best results.