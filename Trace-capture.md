This is for debug purpose only!

First, download the debug firmware [here](https://phunk.me/ACOK14?dl=1) (**Teensy LC only**).

You'll also need to get [RealTerm](https://www.i2cchip.com/realterm/) to capture the traces.  
Install the latest version (3.0.1.44).

Start **RealTerm**, go to **Port** tab, and select **115200** Baud.
![](https://phunk.me/6GK0IF)  
In **Capture** tab, uncheck **Direct**:  
![](https://phunk.me/I2SJY1)

Now, Go back to **Port**. 
If not done yet, flash the beta firmware and restart your Teensy.  
Wait for Windows to detect/install the new hardware, if necessary.  
Back in RealTerm, double click the **Port** field, and select the one named like **XX = /USBSER00X**  
![](https://phunk.me/39FV95)  
Go to the **Capture** tab again, then press **Start: Overwrite**  
![](https://phunk.me/0NFKT6)  

If everything went fine, you should see some writing scrolling on the main view.  
Wait one minute and press **Stop capture**.  
Retrieve the capture file (default is in %APPDATA%\Realterm\capture.txt) and join it to your issue.