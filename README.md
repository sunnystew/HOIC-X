# High Orbit Ion Cannon X
## When drone strikes, fighter jets, and warships fail
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
> [!WARNING]  
> HOIC-X is a tool meant for educational purposes. Either for testing a website with the owner's permission, or testing your own website's DDoS protection. DDoSing a website is **ILLEGAL**. I am not responsible for any attacks launched by this tool.

High Orbt Ion Cannon X is an educational (D)DoS pentesting tool to see how well a website (either hosted on LAN or WAN) can handle a DoS/DDoS attack. With 992 different browser user agents, it will push your website's DDoS protection to the limit!

# Build from source
Open a terminal (cmd for Windows) window in the source code directory, then run:
```
pip install -r requirements.txt
pip install pyinstaller
pyinstaller main.py
```

# How to use
Download the binary from the releases tab (you'll need to build yourself if not on Windows), then run it.
You'll see something like this:
![Splash Screen](ss1.png)
Enter the target web address WITHOUT http(s)://. HOIC-X will do that for you.
Enter the number of threads. Beware that this feature has no limit therefore it can turn your computer into an oven in a few seconds. I recommend 10 threads for low end PCs.
Then, review your settings:
![Review](ss2.png)
And press enter to start CHARGIN TEH LAZER.
While attacking, you'll see this screen:
![Dash](ss3.png)
After stopping, your total, successful, and failed hits will be shown.
![End](ss4.png)