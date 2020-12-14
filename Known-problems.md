# Deprecated since V3.0

***

## The screenshot extension is installed and the pictures are sometimes choppy or only half loaded
The problem is that on the player several times the screenshot script is executed. It happens that the images are processed too fast and there are problems with the output.

<img title="error1" alt="error1" width="200px" src="https://github.com/didiatworkz/screenly-ose-monitor/raw/master/.github/IMAGES/error1.png" />

### Solution:
In the `crontab -e` may be only one entry like this:
```bash
#Ansible: Crontab for screenshot.sh
@reboot sleep 20 && /usr/bin/screenshot.sh >> /var/log/screenshot.log
```
If there are more then delete the first entry!

