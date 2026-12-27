This repo contains:
1. A patch I made for uunicorn's python-validity that allows it to run on FreeBSD.
2. An instruction on how to set up a fingerprint reader so it works on FreeBSD using said patch.
3. A collection of useful settings files and scripts ready to install and use.

This repo does not include any PAM setup. Its focused on making the fingerprint reader work at all.

With the patch I have tested these features:
1. factory reset -- works
2. downlading and installing firmware -- works
2. pairing -- works
3. enrolling -- works
4. verifying -- works
5. deleting an enroll -- works

Overall I see no issues with the port so far. 
Access permissions are set in system-local.con file and will properly restrict users from enrolling others
and doing other bad things.

I only have one reader to test on. It is the one that goes with the Thinkpad X1 Carbon Gen 6 (`06cb:009a`)
At the time of writing it isn't supported by `libfprintd` which subsiquently renders regular `fprintd` useless on its own.



Here's an instruction on how to setup a fingerprint reader on FreeBSD:

Tip: If you're getting strange errors when running python_validity such as `0315` you should reset your reader. Its safe.
     Find its udev number with `usbconfig -l`, then run `usbconf -d udev0.4 reset` (replace the udev number with yours.)
     This is required after factory resetting or setting up for the first time. 


To make fingerprint work correctly you'll need: python-validity driver, open-fprintd, my repo with a patch and scripts.
The entire installation is done *as root!*
Get them and apply my patch:
```bash
git clone https://github.com/uunicorn/python-validity.git /usr/local/libexec/python-validity
git clone https://github.com/Lovelines111/freebsd-validity.git /usr/local/libexec/freebsd-python-validity-patch
git clone https://github.com/uunicorn/open-fprintd.git /usr/local/libexec/open-fprintd
git -C /usr/local/libexec/python-validity apply  /usr/local/libexec/freebsd-python-validity-patch/freebsd.patch 
```

Now make sure you also have these dependencies:
```bash
pkg install python312 py312-dbus py312-gobject3 py312-pyusb py312-cryptography py312-pyyaml dbus fprintd innoextract
```
We're installing `fprintd` package because it provides the `fprintd-something` commands. We will *not* use it as a service!

Now lets install all the files from the repo.
```bash
cd /usr/local/libexec/freebsd-validity
install -o root -g wheel -m 755 validity-start /usr/local/sbin/
install -o root -g wheel -m 755 python_validity /usr/local/etc/rc.d/
install -o root -g wheel -m 755 open_fprintd /usr/local/etc/rc.d/
install -o root -g wheel -m 644 system-local.conf /usr/local/etc/dbus-1
install -m 755 fprintd-factory-reset fprintd-download-firmware /usr/local/sbin
```
`validity-start` is there to reset the driver and start it.
`python_validity` is the daemon for it.
`open_fprintd` is an rc service that talks with the dbus and the driver. 
`system-local.conf` sets access permissions to properly restrict unprevilaged users from having too much control over the reader.


Now lets edit /etc/rc.conf
```bash
sysrc dbus_enable=YES
sysrc open_fprintd_enable=YES
sysrc python_validity_enable=YES
```
Start the services:
```bash
service dbus start
service open_fprintd start
service python-validity start
```

Now you're done.
You can enroll and try verifying. It should work.
use `fprintd-enroll USERNAME` to record your fingerprint.
use `fprintd-verify USERNAME` to match it.


