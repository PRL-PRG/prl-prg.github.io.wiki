## _Our_ Wi-Fi

If you are too lazy to get wired (registering MAC etc., see below), you can use our access point `prlprg`: the password is usually written on white-boards inside 1252/1254, otherwise you can ask Konrad.

## Printer

Since 7/2020, there is a new printing system.

### Printing from USB

The most fool-proof way to print is to put your PDF file in an USB thumb drive and stick it directly into the printer. Then choose the "print from USB" option from the touchscreen menu.

If you can't understand the user interface because it is in Czech, the option to switch to another language is under Pokročile Funkce > Upravit Účet. 

### Printing from your computer

To print directly from your computer, the installation process is a bit more involved. See the [General information](https://help.fit.cvut.cz/print/index.html) and [Setup Instructions](https://help.fit.cvut.cz/print/settings/index.html) in the FIT website.

If you are on Linux, we recommend using the CUPS web interface as described in the Setup Instructions, instead of trying to do it via GNOME settings, etc. Note that in the CUPS web interface, the HTTP authentication you need to provide is your sudo password, not your FIT/CVUT password.

Note from Ryan on Ubuntu 18.04: couldn't access the CUPS page on localhost:631 using Chromium. It said it was an "unauthorized" page. But on Firefox it worked, showing the expected authentication prompt.

## Old: Printer/scanner with a view

147.32.232.58 (12-th floor)
147.32.232.45 (10-th floor, older one)
147.32.232.36 (14-th floor, julst like the one on the 12th)

It is a Konica Minolta bizhub C364e combination printer/scanner. It has a web interface. The printing protocol is LDP.

### Linux Installation

It works (surprisingly well) on Linux with CUPS.

- Download the [driver](https://ict.fit.cvut.cz/~web/current/web/tisk/drivers/BHC364ePPDLinux_200000000MU.zip)
- Extract the `English/CUPS1.2/KOC364UX.ppd`
- Go to CUPS administration [page](https://localhost:631) or run whatever Print Settings app your distro has
- Fill in the following details using the extracted PPD file as a driver
  - URI: `socket://147.32.232.58:9100`
  - Paper source unit: PC-410
  - Finisher: FS-534 
  - Punch unit: PK-520 (2/4 holes)
  - Saddle Kit: SD-511
  - Hard Disk: installed
  - Model: C364/C364e
  - Name: Flying unicorn printer
  - Description: E23434313JG
  - Location: TH:A-1228
- In _Printer Options_
  - Paper Size: A4 
  - Print Type: 2-Sided
  - Staple: Left corner

## User profiles

### Usermap profile

> https://usermap.cvut.cz/ (Site is mostly in English.)

Login with Shibboleth (the centralized auth system in CTU), use just username (ie. `siekkonr` not `siekkonr@fit.cvut.cz`). User profile is available when you click on your name.

Things in user profile: 
- CTU position
- Contact information
- Identitiy information (personal no., rodné číslo)
- CTU password, incl. **[resetting password](https://usermap.cvut.cz/profile/resetPassword)**
- <span style="color: gray">Eduroam password</span> _does not work_! To change it, go to [profile.fit.cvut.cz](https://profile.fit.cvut.cz/en/) (see below).
- Certificate expiration
- Security roles in the system
- ORCID registration

### ICT profile

> https://profile.fit.cvut.cz/

Login with your username.

You can do various technical things in the profile:
- Email delivery
- Eduroam password
- FIT password
- Register MAC-address (Devices)
- SSH keys

Setting up MAC address is necessary to have wired Internet access in the building.

#### Eduroam settings

To set up your eduroam password, go to https://profile.fit.cvut.cz/en/eduroam/.

To connect to eduroam WiFi, use the following settings:
- username with `@fit.cvut.cz`, e.g. `doejohn@fit.cvut.cz` for John Doe
- your eduroam password
- PEAP
- No CA certificate
- MSCHAPv2

### Economical Service Portal

https://pes.cvut.cz

Here you can find payments info, holidays left, etc.

## Help pages

New version: http://man.fit.cvut.cz/  
Old version: https://ict.fit.cvut.cz/

Site is translated to English (old one is not).

Things:
- email setup guide
- Eduroam setup guide, certificates, installer
- printing, paper shredder, binder, etc. guides
- helpdesk contacts

## Personal Web Page

Connect to `fray1.fit.cvut.cz` with your FIT username and _the_ initial password (you can get it from [profile.fit.cvut.cz](https://profile.fit.cvut.cz/en/syspassword/)). Once there, you should have folder `www_users` in your home directory. Anything you put in this folder will be visible in the departmental web pages (`http://users.fit.cvut.cz/~<username>`).

`HTML`, `PHP 5.3.3` and `.htaccess` files are supported.   