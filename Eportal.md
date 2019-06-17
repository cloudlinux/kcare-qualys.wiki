If you have your own eportal then you may want to use this script for servers registered there. Then you should redefine some API endpoints in configuration file like that:
```
[kernelcare]
patches-info = http://your-eportal.example.com
cln-info = http://your-eportal.example.com/admin

keys = ...
```