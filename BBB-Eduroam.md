In order to connect to eduroam, certain settings of the BBB must be changed. Hence, the first step is to access the root user to allow for configuration changes and additons.

1. Enter the root user from the terminal of the beagle bone.
```
$ sudo su
```
2. Move your directory to the connman directory:
```
debian@beaglebone:/var/lib/connman
```
3. Create an `eduroam.config` file. The file should contain:

```
[service_eduroam]
Type=wifi
Name=eduroam
EAP=peap
Phase2=MSCHAPV2
Identity=YOUR_EMAIL
Passphrase=YOUR_PASSWORD
```
4. Enter `exit` into the command line to exit the root user.
5. Enter the connman command line interface and connect the BBB to Eduroam.