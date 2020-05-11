If you have a Linux box at home you probably don't need to read this, you know how to install ansible if you haven't done so already.

If you have a Mac, it's pretty easy..

1) Download <a href="https://brew.sh/" target="_blank">Homebrew</a> by copying and pasting the command listed on their homepage into a terminal window on your Apple machine.
2) Hit enter
3) When it finishes, type "brew install ansible"
4) That's it, you're done.

If you're on Windows...

Well, you're going to need a Unix-like way of doing this.  This is all glued together by a shell script that asks
you questions about your server, and fills in the blanks based on your answers.  The shell script isn't going to work on a Windows machine.

Canonical <a href="https://ubuntu.com/tutorials/tutorial-create-a-usb-stick-on-windows#1-overview" target="_blank">has a guide</a> for making a usb stick that you can use to boot up into a temporary Linux desktop from any computer with a USB port.  With that, you could use everything described here.

Generally:

1) Set up the boot disk from the instructions linked above
2) Come back to this repository in Chrome or Firefox when you've booted from the USB stick
3) Download and unzip the zip from this repository
4) Open a terminal on the Ubuntu desktop running from the usb stick
5) sudo apt install ansible
6) cd Downloads
7) sudo chmod +x ./ngobox
8) ./ngobox

At that point you should be off and running, with the install script asking you for IP addresses and emails for your server.  When it finishes, you should be able to go to whatever subdomain you set up and log into Nextcloud.  You'll want to upload the password files that the installation created to your Nextcloud folder, otherwise they'll be lost when you reboot from the usb stick, and email yourself the Nextcloud admin password from some sort of web mail you can log into from the Ubuntu desktop.

**MOST IMPORTANTLY:**

Read those last sentences above, one more time. The installation auto-generates passwords, and saves them in text files on YOUR computer, not on your server. So if you run all of this from a boot usb stick, you'll need to get those password files before rebooting from the Ubuntu usb stick, otherwise they'll be lost and you won't be able to log into anything you just installed.
