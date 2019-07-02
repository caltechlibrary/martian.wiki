The package `pycurl` may be difficult to install on some systems. Here are some notes.

## CentOS 7

### Missing `libcurl` at installation time

During installation, if you encounter the following error,

```csh
  Downloading https://files.pythonhosted.org/packages/ac/b3/0f3979633b7890bab6098d84c84467030b807a1e2b31f5d30103af5a71ca/pycurl-7.43.0.3.tar.gz (215kB)
     |################################| 215kB 13.5MB/s
    ERROR: Complete output from command python setup.py egg_info:
    ERROR: Traceback (most recent call last):
      File "/tmp/pip-install-3vifex4r/pycurl/setup.py", line 229, in configure_unix
        stdout=subprocess.PIPE, stderr=subprocess.PIPE)
      File "/usr/lib64/python3.6/subprocess.py", line 729, in __init__
        restore_signals, start_new_session)
      File "/usr/lib64/python3.6/subprocess.py", line 1364, in _execute_child
        raise child_exception_type(errno_num, err_msg, err_filename)
    FileNotFoundError: [Errno 2] No such file or directory: 'curl-config': 'curl-config'

    During handling of the above exception, another exception occurred:

    Traceback (most recent call last):
      File "<string>", line 1, in <module>
      File "/tmp/pip-install-3vifex4r/pycurl/setup.py", line 944, in <module>
        ext = get_extension(sys.argv, split_extension_source=split_extension_source)
      File "/tmp/pip-install-3vifex4r/pycurl/setup.py", line 606, in get_extension
        ext_config = ExtensionConfiguration(argv)
      File "/tmp/pip-install-3vifex4r/pycurl/setup.py", line 101, in __init__
        self.configure()
      File "/tmp/pip-install-3vifex4r/pycurl/setup.py", line 233, in configure_unix
        raise ConfigurationError(msg)
    __main__.ConfigurationError: Could not run curl-config: [Errno 2] No such file or directory: 'curl-config': 'curl-config'
    ----------------------------------------
ERROR: Command "python setup.py egg_info" failed with error code 1 in /tmp/pip-install-3vifex4r/pycurl/
```

it means your system does not have `libcurl-devel` installed.  I use `sudo yum install libcurl-devel` to install it.

### Missing GTK3 at installation time

During installation, if you get an error while pip is installing wxPython and the error message contains the following,

```csh
    checking for GTK+ - version >= 3.0.0... no
    *** Could not run GTK+ test program, checking why...
    *** The test program failed to compile or link. See the file config.log for the
    *** exact error that occured. This usually means GTK+ is incorrectly installed.
    configure: error:
    The development files for GTK+ were not found. For GTK+ 2, please
    ensure that pkg-config is in the path and that gtk+-2.0.pc is
    installed. For GTK+ 1.2 please check that gtk-config is in the path,
    and that the version is 1.2.3 or above. Also check that the
    libraries returned by 'pkg-config gtk+-2.0 --libs' or 'gtk-config
    --libs' are in the LD_LIBRARY_PATH or equivalent.
```

it means the GTK3 libraries are not installed.  I installed them using `yum install gtk3-devel`.

### Runtime error from `pycurl`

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