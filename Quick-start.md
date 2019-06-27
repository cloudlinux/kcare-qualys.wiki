You need `pip` to be installed

Download current release https://github.com/cloudlinux/kcare-qualys/releases/download/v0.1.4/kcare_qualys-0.1.4-py2.py3-none-any.whl

Install it
```
$ pip install kcare_qualys-0.1.3-py2.py3-none-any.whl
```

Create config file qualys.conf with 
```
[info]
hostname = qualysapi.qg3.apps.qualys.com
username = xxxxxxxx
password = xxxxxxxx

[kernelcare]
keys = xxxxxxxx
```

Where username and password are credentials for Qualys and keys are kernelcare licenses.

At first you could download a report by its scan-ref
```
$ kcare-qualys fetch scan/1560244999.61890
```

By default, it will save the report in a current directory like 
`scan-1560244999.61890.csv`

When you have a downloaded report you can pass it to the script:
```
$ kcare-qualys -c qualys.conf patch report.csv > patched_report.csv
```
or
```
$ cat report.csv | kcare-qualys -c qualys.conf patch > patched_report.csv
```

Also, you may want to get more detail about which records in a report was affected. In this case, you could use `--verbose` flag like

```
$ kcare-qualys --verbose patch report.csv > patched_report.csv
```