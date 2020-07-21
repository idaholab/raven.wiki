## Compiling and Testing

See [Installation](https://github.com/idaholab/raven/wiki/intallationMain) for first-time installs.

See [Updating RAVEN](https://github.com/idaholab/raven/wiki/Updating-and-testing-RAVEN) for updating and testing RAVEN.

## Running
### Any unix-based systems (e.g. Macintosh, MSYS, Linux)
Use:
```
[~/projects/raven]> ./raven_framework inputfile.xml
```
replacing `inputfile.xml` with the RAVEN input file you want to run.

### Windows systems
* **From PowerShell or CMD**, Use:
```
[~/projects/raven]> bash.exe raven_framework inputfile.xml
``` 
replacing `inputfile.xml` with the RAVEN input file you want to run;

or
* **BATCH file**, Use:

    * Click on the file named `raven_framework.bat` in the ```raven``` directory:
    [[images/raven_framework_bat.png]]
    * This will open up a window requesting to type the input file path/name:
    [[images/raven_framework_bat_prompt.png]]
    * Type the input file name and press ```ENTER```:
    [[images/raven_framework_bat_input_entering.png]]
    * The code will execute

For the users that are using RAVEN at INL on the HPC please refer to this [page](Notes-for-using-on-Falcon)