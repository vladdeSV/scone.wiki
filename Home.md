### Simple Console (scone 🍞) is a quick and easy library to create cross-platform CLI applications.

**scone** acts as a gateway to the console/terminal. Setting up a project with **scone** is easy! Take a look at the following example

```d
import scone;

void main()
{
    //resize the windo
    window.resize(50, 15);
    //set the title
    window.title = "Quick guide!";

    bool run = true;

    while(run)
    //iterate inputs
    foreach(input; window.getInputs())
    {
        //if esc is hit, exit application
        if(input.key == SK.escape) run = false;

        //write information about key-press
        window.write
        (
            2,2,
            input.key, ", ",
            input.controlKey
        );
    }
}
```
