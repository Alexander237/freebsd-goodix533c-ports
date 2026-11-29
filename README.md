# Goodix 533c fingerprint support for FreeBSD

Experimental native FreeBSD ports for the Goodix `27c6:533c` fingerprint reader, based on the Goodix 53x5 driver overlay from [seaweeduk/goodix53x5-libfprint](https://github.com/seaweeduk/goodix53x5-libfprint), PR [#334](https://github.com/seaweeduk/goodix53x5-libfprint/pull/334).

## Tested configuration

- Dell XPS 17 9700, amd64, FreeBSD 15.2-RC1.
- Goodix HTK32 fingerprint sensor, USB ID `27c6:533c`.
- KDE Plasma 6.7.5 and SDDM.
- `libfprint-goodix533c-1.94.10_1` and `fprintd-goodix533c-1.94.5`.

The ports were built, installed and tested successfully on the above laptop. No kernel changes, Linux compatibility layer, proprietary FreeBSD runtime driver, systemd, elogind or KDE rebuild are required.

| Feature | Status |
| --- | --- |
| Automatic source fetching and patching | Working |
| Package build and installation | Working |
| D-Bus activation and persistent daemon | Working |
| Enrollment and verification | Working |
| Incorrect fingerprint rejection | Tested through fprintd |
| Text console login | Working |
| SDDM login | Working; standard password-oriented interface |
| KDE screen unlocking | Working |
| sudo | Working |
| Password fallback | Working |
| Cold reboot | Working |
| Suspend/resume | Untested; suspend disabled on test laptop |

## Source layout and provenance

```text
freebsd-goodix533c-fingerprint/
  README.md
  security/
    libfprint-goodix533c/
    fprintd-goodix533c/
```

Each port includes `Makefile`, `distinfo`, `pkg-descr`, `pkg-plist`, `pkg-message`, original FreeBSD patches and a copy of `files/goodix53x5-tested-pr334-snapshot.tar.gz`.

The overlay is a deterministic repack of the extracted PR 334 snapshot from the original working-port backup. Its exact upstream commit is not established. The original archive SHA256 recorded in the backup is `a887430cb056e02dbb224f93f7c2aa644339d238439835d5e560e27eb64b8fab`. The bundled repack has SHA256 `2f8a4568d29af6cf76af0ca9e5911b9e924e58cb408b26ac1b4337653ead15e6` and size 1233022 bytes.

Upstream libfprint and fprintd release archives are fetched from GitLab; the overlay is fetched automatically from the port's own `files/` directory using a `file://` MASTER_SITES entry. Both archives are checked against `distinfo`. No separate overlay download or manual source patching is needed. This is reproducible source integration, not a guarantee of bit-identical binaries across build environments.

The libfprint port applies the update-result, USB persistence, idle-suspend notification and Meson integration patches. The fprintd port applies the Milan update-save and serviced-session patches, uses basu instead of systemd and explicitly depends on the custom libfprint origin. The libfprint build enables only the Goodix 53x5 driver. Other fingerprint readers are not covered by this build.

## Build and installation

Use a current FreeBSD ports tree at `/usr/ports`. Back up existing custom port directories before copying these ports. From the extracted bundle:

```sh
for p in libfprint-goodix533c fprintd-goodix533c; do
    sudo mkdir -p "/usr/ports/security/$p"
    sudo cp -R "security/$p/." "/usr/ports/security/$p/"
done
```

Build the library first:

```sh
cd /usr/ports/security/libfprint-goodix533c
sudo make clean
sudo make BATCH=yes checksum
sudo make BATCH=yes patch
sudo make BATCH=yes package
sudo make BATCH=yes check-plist
```

The default libfprint options enable DOCS only; check `make showconfig` if saved options exist. Missing dependencies can be installed from packages or built by the ports framework. 

On a fresh installation, inspect conflicting stock packages and their reverse dependencies (`pkg info -r libfprint`, `pkg info -r fprintd`) before removing them. Back them up with `pkg create` if installed. Do not remove packages blindly if other applications depend on them. The stock and custom variants conflict; the patched fprintd must use the patched library.

Install the custom library before building the daemon:

```sh
sudo pkg add /usr/ports/security/libfprint-goodix533c/work/pkg/libfprint-goodix533c-1.94.10_1.pkg
cd /usr/ports/security/fprintd-goodix533c
sudo make clean
sudo make BATCH=yes checksum
sudo make BATCH=yes patch
sudo make BATCH=yes package
sudo make BATCH=yes check-plist
pkg info -d -F work/pkg/fprintd-goodix533c-1.94.5.pkg
sudo pkg add work/pkg/fprintd-goodix533c-1.94.5.pkg
```

The dependency listing must contain `libfprint-goodix533c-1.94.10_1`, not stock libfprint. These commands assume no conflicting packages are installed. For replacement of existing custom packages, see below.

```sh
sudo pkg lock -y libfprint-goodix533c
sudo pkg lock -y fprintd-goodix533c
pkg lock -l
```

Locks prevent accidental upgrades but also prevent routine updates; review security updates manually.

## D-Bus and enrollment

```sh
sudo sysrc dbus_enable=YES
sudo service dbus status
# If not running:
sudo service dbus start
```

The installed D-Bus activation file is `/usr/local/share/dbus-1/system-services/net.reactivated.Fprint.service`. It starts `/usr/local/libexec/fprintd` as root. No separate rc.d service is required on the tested system. The `SystemdService` field does not prevent normal D-Bus activation.

The driver and daemon retain `/var/lib/fprint` for persistent state. If the directory is absent, create it as root (do not overwrite existing state):

```sh
sudo install -d -o root -g wheel -m 0700 /var/lib/fprint
```

As the regular desktop user, without sudo:

```sh
fprintd-list "$(whoami)"
fprintd-enroll -f right-index-finger
fprintd-verify -f right-index-finger
pgrep -laf fprintd
```

Expect the Goodix HTK32 device, successful enrollment (12 stages on the tested driver), and `verify-match (done)`. Repeat verification with an unregistered finger; it must not match. The root daemon handles USB access; broad USB device permission changes are unnecessary for normal daemon operation. Enrollment and verification require appropriate Polkit authorization.

## PAM configuration

Package installation does not edit PAM policies. Keep an authenticated recovery root shell open while editing, back up each existing policy with `cp -p`, and test both fingerprint and password authentication before closing it. Fingerprints are an alternative authentication factor here, not a second factor. Do not bypass mandatory authentication or account restrictions.

### Isolated PAM test

Install `pamtester` (`sudo pkg install pamtester`). Create `/usr/local/etc/pam.d/fingerprint-test`, owned by root:wheel with mode 0644:

```pam
auth required /usr/local/lib/security/pam_fprintd.so
```

```sh
pamtester fingerprint-test "$(whoami)" authenticate
```

Expect `pamtester: successfully authenticated`. Test an incorrect finger as well.

### sudo

Back up `/usr/local/etc/pam.d/sudo`. Insert the following before password authentication, after any mandatory authentication checks, preserving all other rules:

```pam
auth sufficient /usr/local/lib/security/pam_fprintd.so
```

Test with `sudo -k` followed by `sudo id`. Test password fallback by waiting for the fingerprint attempt to fail or time out. Sequential PAM authentication may delay the password prompt.

### Text console login

Back up `/etc/pam.d/login`. The following is the complete tested policy; if your original policy differs, preserve its additional restrictions rather than replacing it blindly.

```pam
# auth
auth sufficient pam_self.so no_warn
auth sufficient /usr/local/lib/security/pam_fprintd.so
auth include system

# account
account requisite pam_securetty.so
account required pam_nologin.so
account include system

# session
session include system

# password
password include system
```

Test from an unused virtual console, keeping the recovery session open.

### SDDM

On the tested FreeBSD installation, `/usr/local/etc/pam.d/sddm` already contains `auth include login`, so it inherits fingerprint authentication from the console policy. Do not add a duplicate fingerprint rule. The greeter still displays its usual password field and proceeds after fingerprint authentication. Empty-password submission + fingerprint auth should work separately confirmed. Keep the existing account, password and session rules.

### KDE Plasma screen unlocking

Create `/usr/local/etc/pam.d/kde-fingerprint` with owner root:wheel, mode 0644:

```pam
auth required /usr/local/lib/security/pam_fprintd.so
```

Leave `/usr/local/etc/pam.d/kde` unchanged. Plasma 6.7.5 uses a separate non-interactive fingerprint authenticator, allowing the existing password authenticator to remain available. The tested password policy uses `unix-selfauth-helper` and `auth include system`.

Lock the screen with Meta+L, scan the enrolled finger, then test password fallback. A visible fingerprint prompt alone does not establish that the PAM service is configured correctly; the missing `kde-fingerprint` file was the cause of the original unlock failure.

## Sensor recovery: Windows-provisioned 533c

Skip this section if enrollment already works. The experimental GM168SEC driver does not provision this sensor's key. If opening the device fails with `Sensor PSK does not match`, consult the upstream `WINDOWS-DUAL-BOOT.md` included inside the overlay archive. If the original Windows installation is available, consider its documented key import procedure instead of resetting the sensor.

**Warning:** the reset below rewrites the sensor key and firmware, invalidates previous fingerprint state, and may fail or damage the device. It was successful on the tested XPS 17 9700; upstream documented testing on an XPS 13 9310. Keep mains power connected, do not suspend or interrupt the process. Do not run this on other USB IDs. Back up important data and do not install Ubuntu over FreeBSD.

Boot Ubuntu 24.04 LTS from a live USB in Try Ubuntu mode. Connect to the network. The following commands are for Ubuntu, not FreeBSD:

```sh
lsusb -d 27c6:533c
sudo apt update
sudo apt install -y podman curl usbutils
sudo systemctl mask --now fprintd.service
mkdir -p ~/goodix-reset
cd ~/goodix-reset
curl -fLO 'http://dell.archive.canonical.com/updates/pool/public/libf/libfprint-2-tod1-goodix/libfprint-2-tod1-goodix_0.0.6-0ubuntu1~somerville1_amd64.deb'
echo 'b921e155fd35b06341a453b9c6f6c4c7101f199aee314403826c517156a4b038  libfprint-2-tod1-goodix_0.0.6-0ubuntu1~somerville1_amd64.deb' | sha256sum -c
```

Stop if checksum verification fails. Create `Containerfile`:

```dockerfile
FROM docker.io/library/ubuntu:24.04
RUN apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends libfprint-2-tod1 gir1.2-fprint-2.0 python3-gi && rm -rf /var/lib/apt/lists/*
COPY *.deb /tmp/
RUN dpkg -i /tmp/*.deb || (apt-get update && apt-get -f install -y)
```

Create `open.py`:

```python
import gi
gi.require_version("FPrint", "2.0")
from gi.repository import FPrint
for d in FPrint.Context().get_devices():
    print("device:", d.get_driver(), d.get_name())
    d.open_sync()
    print("opened")
    d.close_sync()
    print("closed")
```

The rootful Podman variant was used because rootless Podman failed in the live environment. It grants the container broad USB access temporarily; disconnect unrelated USB devices where practical.

```sh
sudo podman build -t goodix-tod-reset .
sudo podman run --rm \
    -v /dev/bus/usb:/dev/bus/usb \
    -v "$PWD/open.py:/open.py:ro" \
    --device-cgroup-rule='c 189:* rwm' \
    --security-opt label=disable \
    goodix-tod-reset python3 /open.py
```

Dell's driver resets the key to all zeroes and reinstalls firmware `GF5288_GM168SEC_APP_13016` during detection. The script may return without printing `opened` because the sensor reenumerates. Wait for it to settle; check `lsusb -d 27c6:533c`. Upstream recommends running `scripts/goodix53x5-detect.sh` before and after the reset and checking for `MATCH`. On the tested laptop the USB device number changed and subsequent FreeBSD enrollment and verification succeeded. Reenumeration alone is not proof of recovery.

Power off Ubuntu, remove the live USB, boot FreeBSD and test enrollment. If a previously imported `/var/lib/fprint/goodix53x5.psk` exists, consult upstream instructions and back it up before removing it after a confirmed zero-key reset. Do not delete the entire state directory. Windows may provision a different key again if used later.

## Updating or rolling back custom packages

Keep a recovery root shell open. Back up the installed packages with `pkg create -o /path/to/backup libfprint-goodix533c fprintd-goodix533c` (create the directory first). Stop active fingerprint clients, then stop the daemon with `pkill -TERM -x fprintd` as root. Unlock both packages, install the new library first and daemon second using `pkg add -f` for same-version replacements, then lock both again. Check `pkg check -d` and `pkg check -s` for the two package names. D-Bus will reactivate the daemon on demand. Retest verification, PAM and graphical unlocking. This procedure was successfully used for the v2 rebuilds without reenrollment or rollback.

If replacement fails, reinstall the backed-up compatible pair in the same order. If removing fingerprint support altogether, restore the original PAM policies and remove the dedicated fingerprint PAM files before uninstalling the modules. Preserve biometric state securely; do not publish it or PSK files in bug reports.

## Troubleshooting

| Symptom | Action |
| --- | --- |
| No devices | Check `usbconfig`, D-Bus status, package versions and daemon logs. |
| PSK mismatch | See Windows recovery section; do not reset a functioning sensor. |
| KDE prompt but no unlock | Check `kde-fingerprint` policy and test it with pamtester. |
| Daemon stuck | Stop active clients, run `sudo pkill -TERM -x fprintd`, then retry verification. |
| Password prompt delayed | Expected with sequential fingerprint-first PAM stacks; wait for fallback. |

Useful diagnostics:

```sh
usbconfig
pkg info -d fprintd-goodix533c
service dbus status
pgrep -laf fprintd
sudo dbus-monitor --system "interface='net.reactivated.Fprint.Device'"
sudo tail -100 /var/log/messages
sudo tail -50 /var/log/auth.log
```

## Limitations and future work

The serviced-session patch uses login1 sleep notifications. `org.freedesktop.login1` was absent on the tested FreeBSD installation; suspend was disabled, so suspend/resume is not validated. Native FreeBSD power-management integration may be needed on systems that suspend. A cold reboot test, broader hardware coverage, and a fresh-system build without the custom library already installed are not separately documented. The ports are experimental, not official FreeBSD ports. An immutable upstream commit and suitable source distribution mechanism should be established before upstream submission. No claim of production-grade biometric security or independent security audit is made.

## Credits and licensing

Based on the FreeBSD libfprint and fprintd ports, upstream [libfprint](https://gitlab.freedesktop.org/libfprint/libfprint), [fprintd](https://gitlab.freedesktop.org/libfprint/fprintd), and the Goodix overlay contributors. The port metadata declares LGPL21 for libfprint and GPLv2 for fprintd; consult the respective upstream license files and overlay notices. Dell's proprietary Linux package is used only for optional one-time recovery and is not distributed in these ports.
