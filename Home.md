# Combinato workshop
**January 17th, 2019 – University of Birmingham**

## Downloading Combinato and the sample data:
1. Download the Windows-adjusted Combinato python toolbox [here](https://github.com/marijeterwal/combinato). Save and unzip everything in the folder “C:\Python27\ArcGIS10.4\Lib\site-packages”. <br>Make sure you do not add another folder layer while extracting the zip-file.
2. In a separate folder, for example in ‘.\Documents\combinato-workshop’, download the sample data [CSC67.ncs](https://uni-bonn.sciebo.de/s/K1NLbTjVmO1Hx19/authenticate). <br>The password is “combi_data”.

## Setting up Python 2.7: 
1. Click the Windows start button and type “environment variables”. Click on ‘Edit environment variables for your account”
2. In the box “User variables for [username]”, select “Path” and click “Edit”.
3. Click “New” and type “C:\Python27\ArcGIS10.4”. 
4. Click “New” again and type “C:\Python27\ArcGIS10.4\Scripts”. Click OK.
5. Under the box titled “User variables for [username]” click “New”. Fill out as follows and click OK: <br>
Variable name: PYTHONPATH <br>
Variable value: C:\Python27\ArcGIS10.4\Lib\site-packages\combinato-windows
6. To test: click the start button and type “powershell” and press Enter. When the blue Powershell window appears, type `python`. If a line appears starting with “Python 2.7.10 (default, …)” you are ready to continue!
7. Type `quit()` and press Enter to return to command line.
8. Run the following lines: <br>
`pip install pip ––upgrade` (You’ll get an error message, that’s ok) <br>
`pip install scipy`<br>
`pip install tables` <br>
9. Navigate to the folder were you unzipped combinato. To do this, type: <br>
`cd C:\Python27\ArcGIS10.4\Lib\site-packages` <br>
Now run: <br>
`pip install PyQt4-4.11.4-cp27-cp27m-win32.whl` <br>
Unless you get scary error messages, you are ready to set up Combinato!

## Setting up Combinato:
1. Navigate to the combinato folder:
`cd combinato-windows``
2. Now run the setup script: <br>
`python setup_options.py` <br>
A line should appear starting with “Found and executed SPC binary”.
3. Now test your combinato setup:  <br>
`python tools\test_installation.py`<br>
A text should appear stating: “Found Combinato. Found SPC binary. ...”. Combinato is working!

## Using Combinato on Windows:
1. Navigate to the data folder by typing (where [YourUsername] is… your username!): <br>
`cd C:\Users\[YourUsername]\Documents\combinato-workshop`
2. Throughout the tutorial, whenever you are calling a file which name starts with css-, keep in mind that you have to do this as follows: <br>
`python C:\Python27\ArcGIS10.4\Lib\site-packages\combinato-windows\[NameOfTheCSS.py] [other arguments]` <br>
So compared to the tutorial, you'll have to:
* Add "python" add the start of the line
* Use the full path to the css file
* Add .py after the filename
3. Tips for using powershell:
* By pressing Up and Down you can scroll through your previous commands. 
* You can navigate through a command with the Left and Right arrows and add or delete text.
* You can copy text by selecting and pressing Enter and pasting using Ctrl+V 
