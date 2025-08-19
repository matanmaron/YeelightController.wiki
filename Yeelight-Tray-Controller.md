A simple Python app to control Yeelight smart bulbs from your Linux desktop. The app runs in the system tray, allowing you to start/stop the connection, input the IP address, and quit the app easily.



**Features**

Input Yeelight bulb IP address directly in the app.

Start/Stop control for the bulb.

Minimize to system tray:

Left-click to restore the window.

Right-click to quit the app.

Option to permanently quit the app from the GUI.

Remembers the last used IP address between sessions.



**Dependencies**

Python 3.13+

[PyQt6](https://pypi.org/project/PyQt6/)

[yeelight](https://pypi.org/project/yeelight/)

Optional (for building a standalone executable):

PyInstaller



**Installation**

Clone the repository

git clone https://github.com/yourusername/yeelight-tray.git
cd yeelight-tray


Create a virtual environment and activate it

python3 -m venv venv
source venv/bin/activate    # Linux/macOS
/# or venv\Scripts\activate   # Windows


Install dependencies

pip install -r requirements.txt



**Usage**

Run the app from your virtual environment:

python yeelight.py


Enter the IP address of your Yeelight bulb in the text box.

Click Start to control the bulb.

Click Stop to stop the connection.

Minimize the app to system tray; left-click to restore, right-click to quit.

Use the Quit button to close the app completely.



**Building a Standalone Executable**

If you want to run the app without Python:

pyinstaller --name YeelightApp --onefile --windowed yeelight.py


The executable will be in dist/YeelightApp.

On Linux, you may need to include PyQt6 platform plugins:

pyinstaller --name YeelightApp --onefile --windowed --add-data "venv/lib/python3.13/site-packages/PyQt6/Qt6/plugins/platforms:platforms" yeelight.py

Limitations

Tested only on Linux; tray functionality may differ on Windows/macOS.

Only supports single bulb IP at a time.

IP address must be reachable on the local network.

Requires Yeelight bulb to have LAN control enabled in the Yeelight app.

PyQt6 tray behavior may require additional dependencies on some Linux distributions.



**Contributing**

Fork the repository.

Create a feature branch (git checkout -b feature-name).

Commit your changes (git commit -m "Add new feature").

Push to the branch (git push origin feature-name).

Open a pull request.



**License**

MIT License — see LICENSE
 for details.