# Troubleshooting
```
  cannot load such file -- termios
```
In some cases the installation of ruby-termios fails.
* Installing via gem into user directory: `gem install --user ruby-termios`
* Manual installation of https://github.com/arika/ruby-termios

Some installations via packet managers are not installing dependencies (like bundler), which causes not loading required gems.
* Installing bundler `gem install --user bunlder`
* Installing ruby development packages for building ruby-termios

```
  ruby-termios is not part of the bundle. Add it to Gemfile
```

Ruby-termios is not loaded
* manual installation (previous point)
* adding installation path into $LOAD_PATH

```
  Aborted (core dumped)
```
Might me an old Metasploit installation using an old version of ruby
* Manual installation of Metasploit without using binary packages

```
TTY is not responing correct. Example:
msf post(senddata) > sessions -i 12
[*] Starting interaction with 12...
handle_crtl_c() 1
handle_crtl_c() 1
end this shell with "#__stop__"
__interactive__rescue
Background session 12? [y/N]  ^M^M^M^M^M^Z
```
* Sending [CRTL-z] for suspending process and `fg` for resuming sometime helps. This happens sometimes if a shell/session is not responding anymore.