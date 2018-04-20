## _Our_ Wi-Fi

If you are too lazy to get wired (registering MAC etc., see below), you can use our access point `prlprg`: the password is usually written on white-boards inside 1252/1254, otherwise you can ask Konrad.

## Printer/scanner with a view

147.32.232.58 (12-th floor)
147.32.232.45 (10-th floor)

It is a Konica Minolta bizhub C364e combination printer/scanner. It has a web interface. The printing protocol is LDP.

The printer is located in room 1228. You need a key to enter it. In addition to network printing and sending scans via email, you can print/scan by inserting a USB pendrive into it. The admin is: Tomáš Kadlec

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