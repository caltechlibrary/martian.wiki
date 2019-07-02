The package `pycurl` may be difficult to install on some systems. Here are some notes.

## CentOS 7

After installing Martian, upon attempting to run `bin/martian`, I got the following error:

```csh
bin/martian -h                                                                 ~/repos/martian
Traceback (most recent call last):
  File "bin/martian", line 24, in <module>
    from martian.__main__ import main as main
  File "/home/mhucka/repos/martian/bin/../martian/__main__.py", line 77, in <module>
    from martian.tind import Tind
  File "/home/mhucka/repos/martian/bin/../martian/tind.py", line 22, in <module>
    import pycurl
ImportError: pycurl: libcurl link-time ssl backend (nss) is different from compile-time ssl backend (none/other)
```

After some false starts, eventually the solution was the following (here using CSH syntax):

```csh
pip3 uninstall pycurl
setenv PYCURL_SSL_LIBRARY nss
pip3 install pycurl --global-option="--with-nss"
pip3 install pycurl
```
