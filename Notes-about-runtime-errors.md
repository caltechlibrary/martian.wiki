Here are some notes about unobvious runtime errors I've encountered.

## CentOS 7

I set the environment variable `LC_ALL` in my `.cshrc`, but apparently that's a problem for some Python 3 packages.  The manifestation of this issue in Martian is an error that looks like this:

```
UnicodeEncodeError: 'ascii' codec can't encode character '\u25cf' in position 12: ordinal not in range(128)
```

The solution is to do `unsetenv LC_ALL` in my shell, and try running Martian again.
