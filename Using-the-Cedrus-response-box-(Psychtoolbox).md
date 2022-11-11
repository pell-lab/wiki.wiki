The Cedrus response box is specifically supported by Psychtoolbox, which means that there is a function that specifically addresses Cedrus. So, to initialize the device you should write at the beginning of your script:

```Matlab
s1 = CedrusResponseBox('Open', 'COM5');
```
where s1 is an arbitrary variable name. For the purpose of this entry, I will stick to this choice. `'COM5'` refers to the computer's digital port where the Cedrus response box is currently connected (COM5 at the time of writing this entry).

Whenever you want to receive a response for a participant, it is good practice to first clear the queue of pending events in the device with `'FlushEvents'`; this way, you make sure that the participant's response will be registered. Then, you allow the participant to respond with the `'GetButtons'` argument. You assign this call to a variable (in the example below `evt`) which will now be a structure containing all the information associated with the button press. 

```Matlab
CedrusResponseBox('FlushEvents', s1);
evt = CedrusResponseBox('GetButtons', s1);
```

Then, to get the information you need, you can extract the corresponding fields. For instance, to get 


