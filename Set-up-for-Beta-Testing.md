TD Helper v2
============

If you are already running the prior version of TD Helper v1.0.7.8 (TDH1) then you do not need to install .NET 4.5 or python >= 3.4 otherwise both of these are mandatory requirments and you should search for instruction on installing these on your favourite search engine.

Download the latest version of TDHelper v2 (TDH2) from the [releases](https://github.com/MarkAusten/TDHelper/releases) page, open the file in Windows Explorer, select all the files and copy them to a new folder. The files do not need to go in "c:\Program Files\" or "c:\Program File (x86)\" and can live on any hard-drive. I have set up TDH2 in e:\ED\TDH2 and it works fine from this secondary hard-drive. 

Right-click on the TDHelper.exe file and send to the Desktop as a short cut.

Install the latest versions of Trade Dangerous (TD) and EDDBlink in a new folder for TD. I suggest 'TD' as a sub-folder of the TDHS folder.

The latest version of TD can be found at https://github.com/eyeonus/Trade-Dangerous. Point your browser at this page and click the "Clone or download" button followed by the "Download ZIP" button. TD will be downloaded to your computer. Locate the ZIP file, open it in Windows Explorer, copy and paste all the files to the new trade dangerous folder you created.

The latest version of EDCE can be found at https://github.com/Andargor/edce-client. Point your browser at this page and click the "Clone or download" button follwed by the "Download ZIP" button. EDCE will be downloaded to your computer. Locate the ZIP file, open it in Windows Explorer, copy and paste the files to a new folder on your computer.

Open a command window to the 'cdce' folder. and enter the following command:

`python client-setup.py`

Note. You may need to enter the version number of python on a Mac computer. If you have version 3.7 installed, fo example, then  you should enter the command as:

`python3.7 client-setup.py`

Follow the instructions to enter your Frontier Store username and password.

Once that has completed, log on to the email that you used to set up your Frontier Store account and note down the verification code that you should have received from Frontier.

Now enter the following command:

`python edce_client.py`

Enter your verification code when asked. If all is working correctly EDCE will display your commander name, the current system and station and your current ship.

At this point you are ready to set up TDhelper.

Open a CMD window and locate the new traddangerous folder and run the following command:

`python trade.py import -P eddblink -O clean`

This will rebuild the trade dangerous database.

Once that has completed double-click the TDHelper shortcut on the desktop. TDHelper will now ask you to locate a number of files. 

The first will be the python.exe file. If you do not know where this is located and you have the prior version of TD Helper installed, start up the prior version of TD Helper and open the settings window. You will be able to see the python.exe location here. If you do not have a prior version of TD Helper then use the Windows Search. 

Once you have located the python.exe file TDH2 will ask you to locate the trade.py file in the tradedangerous folder. Ensure that you select the newly downloaded version and not an old copy that you have on your hard-drive. 

Next you will be asked to locate the 'edce_client.py' file and finally, TDHelper will ask you to locate the AppConfig.xml file. You should use this [link](https://support.frontier.co.uk/kb/faq.php?id=108) to find the correct location for your installation..

Note that if you cancel out of any of the file selection windows TDH2 will give you a warning message and exit once you have pressed the 'OK' button. You will not be able to use TDH2 until you have located the python.exe, the trade.py and AppConfig.xml files.

Once you have located all the required files wait a few seconds for the database to be rebuild and the net log files read. You may see a 'Rebuilding Database' or 'Reading net logs' message appear if the process takes longer than 5 seconds. If you have a lot of net log files, then the wait for something to happen the first time could take some time, so please be patient.

If you have a re-buy percentage that is not 5% you should now open the settings form and enter your re-buy percentage there in the appropriate place Once done, close the settings form. If you are an alpha backer, then your re-buy percentage will be 2.5%. For a beta backer this is 3.75%

If you have installed EDCE the you can press the "Cmdr Profile" button to set up the available ships. TDH2 should download your profile and create an entry in the list of avilable configurations, one for each ship you have in the game. It will also select your current ship and switch to that load out.

You will need to enter the laden and unladen values and the cargo capacity for all your ships as the commander profile does not include these. The cargo capacity will be set correctly for the current ship since the profile reports this, but not the jump ranges.

You could open the tdh.ini file and enter the data manually if so desired, it is an INI file and therefore easy to read.

A very practical way to do this is to open tdh.ini in your favourite text editor, Notepad++ is a very good editor, run Elite, go to the Shipyard and your stored ships and cycle through them one at a time entering the cargo capacity, laden and unladen jump ranges for each ship. I curently have 35 ships and it took about 15 minutes to update the information in the manner just described.

Save the ini file and a backup copy somewhere safe just in case something does go wrong with TDH2 and you lose all that information. If this should happen, close TDH2, copy the saved INI file back to the TDH2 folder and start TDH2 up again.

TDH2 is set up and ready to use.