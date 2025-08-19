# Yeelight Tray Controller

A lightweight Python desktop app to control Yeelight smart bulbs from your Linux system tray.

---

## 🌟 Features

* Input your Yeelight bulb IP directly in the app.
* Start/Stop control for the bulb.
* Minimize to system tray:

  * **Left-click** restores the window.
  * **Right-click** quits the app.
* Quit button to close the app completely.
* Remembers the last used IP address between sessions.

---

## ⚙️ Dependencies

* Python 3.13+
* [[PyQt6](https://pypi.org/project/PyQt6/)](https://pypi.org/project/PyQt6/)
* [[yeelight](https://pypi.org/project/yeelight/)](https://pypi.org/project/yeelight/)

Optional (for building a standalone executable):

* [[PyInstaller](https://www.pyinstaller.org/)](https://www.pyinstaller.org/)

---

## 🛠 Installation

1. **Clone the repository**

```bash
git clone https://github.com/yourusername/yeelight-tray.git
cd yeelight-tray
```

2. **Create and activate a virtual environment**

```bash
python3 -m venv venv
source venv/bin/activate    # Linux/macOS
# or venv\Scripts\activate   # Windows
```

3. **Install dependencies**

```bash
pip install -r requirements.txt
```

---

## 🚀 Usage

Run the app:

```bash
python yeelight.py
```

1. Enter the IP address of your Yeelight bulb.
2. Click **Start** to control the bulb.
3. Click **Stop** to stop the connection.
4. Minimize to system tray: left-click to restore, right-click to quit.
5. Click **Quit** to close the app completely.

---

## 📦 Building a Standalone Executable

Create an executable with PyInstaller:

```bash
pyinstaller --name YeelightApp --onefile --windowed yeelight.py
```

Executable will be in `dist/YeelightApp`.

Linux tip: include PyQt6 plugins:

```bash
pyinstaller --name YeelightApp --onefile --windowed --add-data "venv/lib/python3.13/site-packages/PyQt6/Qt6/plugins/platforms:platforms" yeelight.py
```

---

## ⚠️ Limitations

* Tested on **Linux only**; tray behavior may differ on Windows/macOS.
* Supports **one bulb IP at a time**.
* IP must be reachable on the local network.
* Yeelight bulb must have **LAN control enabled** in the Yeelight app.
* PyQt6 tray functionality may need additional packages on some Linux distributions.

---

## 🤝 Contributing

1. Fork the repository.
2. Create a branch: `git checkout -b feature-name`
3. Commit your changes: `git commit -m "Add feature"`
4. Push to your branch: `git push origin feature-name`
5. Open a pull request.

---

## 📄 License

MIT License — see [[LICENSE](https://chatgpt.com/c/LICENSE)](LICENSE) for details.