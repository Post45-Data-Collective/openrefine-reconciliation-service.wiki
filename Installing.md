# OpenRefine

First step is to install OpenRefine. Download [here](https://openrefine.org/download) and follow these [install intructions](https://openrefine.org/docs/manual/installing). 

# Mac 

The easiest way to get started with BookReconciler is to use the Electron App. Download from [the release page](https://github.com/Post45-Data-Collective/openrefine-reconciliation-service/releases).

Newer Macs (2020+) use Apple Silicon while older Macs use Intel. 
* Open the .dmg file and drag BookReconciler to Applications
* Right-click BookReconciler.app → Open
* Click "Open" when macOS shows security warning (if needed)

# Windows

On windows download the Windows from [the release page](https://github.com/Post45-Data-Collective/openrefine-reconciliation-service/releases). You may run into these prompts:

<img width="551" height="510" alt="Screenshot 2025-12-17 002243" src="https://github.com/user-attachments/assets/cf8af4b9-ceb8-4e17-b77a-633cd785d064" />

Click More Info and then:

<img width="548" height="514" alt="Screenshot 2025-12-17 002251" src="https://github.com/user-attachments/assets/c8a023e0-b071-4f44-9ff7-848670b6239e" />

Run Anyway

Once installed on both Mac or Windows you should see two screens, the App and the configuration web browser:

<img width="1069" height="874" alt="Screenshot 2025-12-17 002334" src="https://github.com/user-attachments/assets/c1001ee6-1174-4f9e-9ccd-4ff476a97f50" />


# Docker

There is also a docker image for any system / linux. It comes with a docker compose file so simply run the command line command `docker compose up` and head to http://127.0.0.1:5001 in your web browser.

# Python
You can also run the program as python script. 

```
pip3 install -r requirements.txt
./run_dev_server.sh
```




