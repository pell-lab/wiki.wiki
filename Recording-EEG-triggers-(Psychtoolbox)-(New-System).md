## Preparation
This entry describes how to send triggers during an EEG experiment using PsychToolbox and our current setup with the new LiveAmp. Previously we have used MATLAB's `serial()` and related functions to send triggers. However, now, we can use `IOPort()`, which is more efficient and much easier to understand and implement.

Importantly. **Recorder** must be set up correctly on the recording computer. In particular, we must ensure that that the digital port settings are correct. Our TriggerBox has the capacity to send up to 8 bits of information, or 256 different packets of information (e.g., numbers between 0 and 255). However, the Recorder default settings mask 4 bits, allowing only 4 bits to be used, or only 16 different packets of information (e.g., numbers between 0 and 15). Typically, we need to use a broader range of data packets to code different conditions and events during our EEG experiments. 

Click on **Amplifier > Digital Port Settings...**. By default, the digital port settings look something like this:
  
![](https://github.com/pell-lab/wiki/blob/main/triggerbox/recorder_trigger_ss1.png)

Here, only 4 bits are assigned to "stimulus", masking the other 4 bits. Let's change this; just rename bits 6-9 and click OK:
  
![](https://github.com/pell-lab/wiki/blob/main/triggerbox/recorder_trigger_ss2.png)



## Sending triggers from PsychToolbox

Now we should be able to send triggers from the Presentation computer using MATLAB PsychoToolbox. This is very simple to achieve using `IOPort()`. First of all, we need to start the digital port at the beginning of the experiment with `TB = IOPort('OpenSerialPort', 'COM7', 'BaudRate=115200, DataBits=8')` where `TB` is of course interchangeable with any other variable name. `COM 7` specifies the computer's serial port our triggerbox is connected to. At the time of writing this entry, it is the COM7. If this ever changes, find the new port by following these instructions: Open **Device Manager** > Click on **View** in the menu bar and select **Show hidden devices** > Locate **Ports (COM & LPT)** in the list > Check for the com ports by expanding the same.

Then, whenever you want to send a trigger, say 200, use `IOPort('Write', TB, uint8(92), 0)` where TB corresponds to the variable name assigned before. `uint8()` is necessary to send 8-bit packets, and `0` specifies that the packet should be sent completely before running the next line in the script. Then, it is important to reset the TriggerBox to its 0 baseline with `IOPort('Write', TB, uint8(0), 0)`; however, the manual recommends allowing for at least one sampling cycle before sending subsequent triggers, so something you could do is pause for a couple milliseconds (at least 2 for a 500Hz sampling rate) with `pause()`, for example: `pause(0.04)`.

Finally, at the end of your experiment, we must not forget to close the connection with `IOPort(‘Close’, TB)`.

So this is all the code needed to initialize the digital port, send triggers to the recording computer, and close the connection with the Trigger Box:

```Matlab
TB = IOPort('OpenSerialPort', 'COM7', 'BaudRate=115200, DataBits=8'); % initialize digital port

% [...] Experiment code

IOPort('Write', TB, uint8(200), 0); % send '200' trigger
pause(0.04);                        % wait 4 ms
IOPort('Write', TB, uint8(0), 0);   % end trigger

% [...] Experiment code and many more triggers

IOPort(‘Close’, TB); % close connection with digital port
```

