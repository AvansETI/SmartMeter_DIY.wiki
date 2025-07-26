A few simple steps are necessary to connect your local Home Assistant system to the smart meter interface.

**First**: Make sure that your smart meter interface has a static IP address assigned, or a reserved lease in your home's DHCP server (most likely your ISP’s internet router).

**Second**: Install the DSMR Smart Meter add-on in Home Assistant. This add-on is included in the default repository, so there’s no need to install HACS.

**Third**: Configure the smart meter in Home Assistant by entering the static or reserved IP address and using port number 3141.

You're all set! You can now configure the Energy Dashboard using the newly added entities.