TD Helper v2.0.0.0-Beta
=======================

If you are already running the prior version of TD Helper v1.0.7.8 (TDH1) then you do not need to install .NET 4.5 or python >= 3.4 otherwise both of these are mandatory requirments and you should search for instruction on installing these on your favourite search engine.

Download TDHelper v2.0.0.0-Beta (TDH2) from https://github.com/MarkAusten/TDHelper/releases/download/untagged-b0da88cc19420fc772bc/TDHelper-v2.0.0.0-Beta.zip, open the file in Windows Explorer, select all the files and copy them to a new folder. The files do not need to go in "c:\Program Files\" or "c:\Program File (x86)\" and can live on any hard-drive. I have set up "TDH2 in e:\ED\TDH2" and it works fine from this secondary hard-drive. 

Right-click on the TDHelper.exe file and send to the Desktop as a short cut.

Install the latest versions of Trade Dangerous (TD) and EDDBlink in a new folder for TD named "tradedangerous" as a sub-folder of your new TDH2 folder.

The latest version of TD can be found at https://github.com/eyeonus/Trade-Dangerous. Point your browser at this page and click the "Clone or download" button followed by the "Download ZIP" button. TD will be downloaded to your computer. Locate the ZIP file, open it in Windows Explorer, copy and paste all the files to the new tradedangerous folder you created.

The latest version of EDDBlink can be found at https://github.com/eyeonus/EDDBlink. Point your browser at this page and click the "Clone or download" button follwed by the "Download ZIP" button. EDDBLink will be downloaded to your computer. Locate the ZIP file, open it in Windows Explorer, copy and paste the eddblink_plug.py file to the plugins folder in the tradedangerous folder you have recently created.

The latest version of EDCE can be found at https://github.com/Andargor/edce-client. point your browser at this page and click the "Clone or download" button follwed by the "Download ZIP" button. EDCE will be downloaded to your computer. Locate the ZIP file, open it in Windows Explorer, copy and paste the files to a new folder on your computer, I suggest that you use 'edce_client' under the new TDHelper folder.

Open a command window to the cdce_client folder. and enter the following command:

`python edce-setup.py`

Follow the instructions to enter your Frontier Store username and password.

Once that has completed, log on to your email and note down the verification code that you should have received from Frontier.

Now enter the following command:

`python edce_client.py`

Enter your verification code when asked. If all is working correctly EDCE will display your commander name, the current system and station and your current ship.

At this point you are ready to set up TDhelper.

Open a CMD window and locate the new traddangerous folder and run the following command:

`python trade.py import -P eddblink -O clean`

This will rebuild the trade dangerous database.

Once that has completed double-click the TDHelper shortcut on the desktop. TDHelper will now ask you to locate a number of files. The first will be the python.exe file. If you do not know where this is located and you have the prior version of TD Helper installed, start up the prior version of TDH2 and open the settings window. You will be able to see the pythin.exe location here. If you do not have a prior version of TD Helper then use the windows Search. Once you have located the pythin.exe file TDH2 will ask you to locate the trade.py file in the tradedangerous folder. Ensure that you select the newly downloaded version and not an old copy that you have on your hard-drive. finally, TDHelper will ask you to locate the AppConfigLocal.xml file. Is is normally found in "c:\users\<your user name>\Appdata\Local\Frontier_Developments\Products\elite-dangerous-64". If you do not have a normal instalation then use Window search to locate the AppConfigLocal.xml file.

Note that if you cancel out of any of the file selection windows TDH2 will throw an exception. Simply click on the "Quit" button and try again.

You will note that there are three main differences between TDH2 and TDH1. Firstly the version number in the title bar, secondly the "E"button has been removed and thirdly only the "Update DB" button remains from all the maddavo update/import options that used to be available. On pressing the "Update DB button" TDH2 will call the new trade.py file with the correct parameters to use the EDDBlink system.

So far the changes to TDH2 are few, just enough to be able to use it again. I plan to make further bug fixes once the current changes have been tested.

Pleae note that now that Pilot's Log works correctly, clicking on the "C" button now also works correctly.