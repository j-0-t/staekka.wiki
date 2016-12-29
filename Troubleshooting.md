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
Abort session 10? [y/N]  ^M
```
* Sending [CRTL-z] for suspending process and `fg` for resuming sometime helps.