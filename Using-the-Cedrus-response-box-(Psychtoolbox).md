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

Then, to get the information you need, you can extract the corresponding fields. For instance, to get the information about the button pressed and the reaction time, you write the following:
```Matlab
key = evt.button - 2;
rts = evt.ptbfetchtime;
```
A few notes about these lines of code:
* for some reason, in our equipment, `evt.button` currently yields a button number that is 2 numbers higher that the actual button pressed; hence the `-2`.
* `evt.ptbfetchtime` gives the system's clock time at the time of execution. In order to calculate the time elapsed since a previous event of interest, for instance a stimulus presentation, you must rest the time at the time of that event. E.g.:

```Matlab
t1 = Screen('Flip', window);          % display stimulus and save the time in variable t1
CedrusResponseBox('FlushEvents', s1); % clear the queue
rts(i) = evt.ptbfetchtime - t1;       % extract response time information
```
At the end of the script, when you want to shut down the response box, run:
```Matlab
CedrusResponseBox('CloseAll');
```

***
#### Extra
For our recent experiment, we needed that the participant responded within 5 seconds, or else the experiment should continue by itself. There is no Psychtoolbox or `CedrusResponseBox` function to achieve this, but I found a workaround:

```Matlab
CedrusResponseBox('FlushEvents', s1);              % clear queue
for t = 1:10                                       % 10 repetitions of the loop
    WaitSecs(.5);                                  % wait .5 seconds
    evt = CedrusResponseBox('GetButtons', s1);     % read if a button has been pressed (in the last .5 seconds)
    if ~isempty(evt)                               % check if evt variable is NOT empty
        keys(i) = evt.button - 2;                  % save button information in ith index of preallocated matrix
        rts(i) = evt.ptbfetchtime - t2;            % save response time information in ith index of preallocated matrix
        break                                      % break the for loop
    end    
end
```
In a nutshell, it checks every 0.5 seconds whether a button has been pressed. As long as it is not the case, it continues to do this every 0.5 seconds 10 times (5 seconds). If at a given loop run a button has been pressed, it breaks the loop and the script continues.









