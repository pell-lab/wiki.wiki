### Initialising the module

Our EEG signal amplifier includes an *event marking module* to register hardware triggers within our data. To use it with Psychtoolbox, we need to include some lines of code to activate it for our experiment as a *serial port* and start sending triggers/event markers.

First, to activate the module, use the `serial` function and specify the serial port associated with it. Assign the result to a variable (in the example below, 's'). In its current state, the port associated with the module is **COM6**. If this changes in the future (because of a system update of hardware reconfiguration), please edit this entry.

Then, use the `set` function to set up the module with the desired and required specifications, and `fopen` to open the module for your current experiment run. Finally, send the first trigger, **'RR'**, to initialize the trigger box and clear all TTL input lines. To send triggers, use the `fprintf` function with the serial port variable as the first argument. Thus, your first few lines of code as related to the event marking module and trigger recording will probably look like this:

```Matlab
s = serial('COM6');
set(s, 'BaudRate', 115200, 'DataBits', 8, 'Parity', 'none', 'StopBits', 1, 'FlowControl', 'none', 'Terminator', '');
fopen(s);
fprintf(s, 'RR');
```
### Recording triggers

When you need to record a trigger in your experiment you will need to use two lines of code:

```Matlab
fprintf(s, '00'); %stop
fprintf(s, '%02X', 20); %send
```
The first line makes sure that no trigger is currently being sent, so the module is available; '00' signifies **stop**. 
The second line is the actual trigger. In this example, a trigger coded as 20 is being sent. You can send any number between 0 and 255, corresponding to the 256 possible values in the one byte (8 bits) that the module supports. You have to specify '%02X' as the *format* argument to send the trigger as 'two hex byte' chunks.

### Closing module  

Finally, clear the TTL input lines and close the connection to the module with the following lines of code:

```Matlab
fprintf(s, 'RR');
fclose(s);
delete(s);
clear s
```
Sending the 'RR' trigger here to clear the TTL input lines and deleting the module variable is optional, but it is good practice. 


##### References:
* [The user manual](https://www.blackboxtoolkit.com/docs/pdf/USBTTLv1r18.pdf)
* Brain Products' [Communication with the trigger port: A beginner’s guide](https://pressrelease.brainproducts.com/trigger-beginners-guide/)