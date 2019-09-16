* Fedora OS info
```
[me@fedora01t ]$ cat /etc/redhat-release
Fedora release 30 (Thirty)
[me@fedora01t ]$

```
* create "me" account in wheel group to gain sudo as root privilage.

```
[me@fedora01t ~]$ id me;sudo grep ^%wheel /etc/sudoers
uid=35515(me) gid=35515(me) groups=35515(me),4(adm),10(wheel),992(nagios)
%wheel  ALL=(ALL)       ALL
[me@fedora01t ~]$

```
* Install rust and cargo
```
me@fedora01t ]$ sudo dnf install -y rust cargo
```
* Install Rust envionment
```
[me@fedora01t ]$ rpm -qa |egrep '^rust-|cargo'
rust-1.37.0-1.fc30.x86_64
cargo-1.37.0-1.fc30.x86_64
rust-srpm-macros-10-1.fc30.noarch
rust-std-static-1.37.0-1.fc30.x86_64
[me@fedora01t ]$

```
* Adding cargo/bin into PATH variable.
```
[me@fedora01t ~]$ grep cargo ~/.bashrc
    PATH="$HOME/.local/bin:$HOME/bin:/home/me/.cargo/bin:$PATH"
[me@fedora01t ~]$
```

* clone  abscissa source git repo via https protocol.

```
git clone https://github.com/iqlusioninc/abscissa/

```
* Install the abscissa binary
```
[me@fedora01t abscissa]$ cargo install abscissa  --force
<snipped>
  Compiling gumdrop v0.6.0
   Compiling failure v0.1.5
   Compiling handlebars v2.0.2
   Compiling abscissa_core v0.3.0
   Compiling abscissa v0.3.0
    Finished release [optimized] target(s) in 6m 35s
   Replacing /home/me/.cargo/bin/abscissa
    Replaced package `abscissa v0.3.0` with `abscissa v0.3.0` (executable `abscissa`)
[me@fedora01t abscissa]$

```

* abscissa help
```
[me@fedora01t abscissa]$ abscissa
abscissa 0.3.0
Tony Arcieri <tony@iqlusion.io>
Application microframework with support for command-line option parsing, configuration, error handling, logging, and terminal interactions. This crate contains a CLI utility for generating new applications.

USAGE:
    abscissa <SUBCOMMAND>

SUBCOMMANDS:
    help       show help for a command
    new        create a new Abscissa application from a template
    version    display version information
[me@fedora01t abscissa]$

```
* Create a new command line app called hello

```
[me@fedora01t ~]$ abscissa new hello
     Created `hello` (application directory)
     Created new file: Cargo.toml
     Created new file: README.md
     Created new file: src/application.rs
     Created new file: src/bin/hello/main.rs
     Created new file: src/commands.rs
     Created new file: src/commands/start.rs
     Created new file: src/commands/version.rs
     Created new file: src/config.rs
     Created new file: src/error.rs
     Created new file: src/lib.rs
     Created new file: src/prelude.rs
     Created new file: tests/acceptance.rs
     Running git init hello
    Finished `hello` generated in 0.01s
[me@fedora01t ~]$

```
* Change authors to yourself as "me at gmail.com"
```
[me@fedora01t hello]$ perl -pi -e 's!authors = \[\]!authors = ["me at gmail.com"]!' Cargo.toml
[me@fedora01t hello]$

```
* Generate hello binary
```
[me@fedora01t hello]$ cargo install --path .
  Installing hello v0.1.0 (/home/me/hello)
    Updating crates.io index
   Compiling proc-macro2 v0.4.30
   Compiling proc-macro2 v1.0.3
   Compiling unicode-xid v0.1.0
   Compiling syn v0.15.44
   Compiling unicode-xid v0.2.0
   Compiling syn v1.0.5
   Compiling autocfg v0.1.6
   Compiling libc v0.2.62
   Compiling cc v1.0.45
   Compiling memchr v2.2.1
   Compiling fnv v1.0.6
   Compiling ident_case v1.0.1
   Compiling strsim v0.7.0
   Compiling failure_derive v0.1.5
   Compiling serde v1.0.100
   Compiling cfg-if v0.1.9
   Compiling log v0.4.8
   Compiling rustc-demangle v0.1.16
   Compiling arc-swap v0.4.2
   Compiling lazy_static v1.4.0
   Compiling regex-syntax v0.6.12
   Compiling semver-parser v0.7.0
   Compiling zeroize v0.9.3
   Compiling canonical-path v2.0.2
   Compiling termcolor v1.0.5
   Compiling num-traits v0.2.8
   Compiling num-integer v0.1.41
   Compiling generational-arena v0.2.2
   Compiling thread_local v0.3.6
   Compiling backtrace-sys v0.1.31
   Compiling time v0.1.42
   Compiling signal-hook-registry v1.1.1
   Compiling wait-timeout v0.2.0
   Compiling quote v0.6.13
   Compiling quote v1.0.2
   Compiling aho-corasick v0.7.6
   Compiling signal-hook v0.1.10
   Compiling backtrace v0.3.37
   Compiling regex v1.3.1
   Compiling serde_derive v1.0.100
   Compiling darling_core v0.9.0
   Compiling synstructure v0.10.2
   Compiling gumdrop_derive v0.6.0
   Compiling gumdrop v0.6.0
   Compiling chrono v0.4.9
   Compiling secrecy v0.2.2
   Compiling toml v0.5.3
   Compiling semver v0.9.0
   Compiling darling_macro v0.9.0
   Compiling failure v0.1.5
   Compiling darling v0.9.0
   Compiling abscissa_derive v0.3.0
   Compiling abscissa_core v0.3.0
   Compiling hello v0.1.0 (/home/me/hello)
    Finished release [optimized] target(s) in 5m 37s
  Installing /home/me/.cargo/bin/hello
   Installed package `hello v0.1.0 (/home/me/hello)` (executable `hello`)
[me@fedora01t hello]$

```
* test run hello
```
[me@fedora01t hello]$ cargo install --path . --force
  Installing hello v0.1.0 (/home/me/hello)
    Updating crates.io index
   Compiling hello v0.1.0 (/home/me/hello)
    Finished release [optimized] target(s) in 12.05s
   Replacing /home/me/.cargo/bin/hello
    Replaced package `hello v0.1.0 (/home/me/hello)` with `hello v0.1.0 (/home/me/hello)` (executable `hello`)
[me@fedora01t hello]$ hello
hello 0.1.0
me at gmail.com

USAGE:
    hello <SUBCOMMAND>

SUBCOMMANDS:
    help       get usage information
    start      start the application
    version    display version information
[me@fedora01t hello]$ hello help
hello 0.1.0
me at gmail.com

USAGE:
    hello <SUBCOMMAND>

SUBCOMMANDS:
    help       get usage information
    start      start the application
    version    display version information
[me@fedora01t hello]$ hello start
Hello, world!
[me@fedora01t hello]$

```
* Running hello test case
```
[me@fedora01t hello]$ cargo test
    Updating crates.io index
   Compiling proc-macro2 v0.4.30
   Compiling proc-macro2 v1.0.3
<snipped> 

   Compiling toml v0.5.3
   Compiling chrono v0.4.9
   Compiling abscissa_core v0.3.0
   Compiling hello v0.1.0 (/home/me/hello)
    Finished dev [unoptimized + debuginfo] target(s) in 2m 01s
     Running target/debug/deps/hello-ea669dcfa07a2481

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out

     Running target/debug/deps/hello-5bd47e79d3daee9d

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out

     Running target/debug/deps/acceptance-f2a1da824e8fa382

running 5 tests
+ run: cargo run -- start
    Finished dev [unoptimized + debuginfo] target(s) in 0.06s
     Running `target/debug/hello start`
test start_no_args ... ok
+ run: cargo run -- start acceptance test
    Finished dev [unoptimized + debuginfo] target(s) in 0.05s
     Running `target/debug/hello start acceptance test`
test start_with_args ... ok
+ run: cargo run -- -c /tmp/app-2019-09-15-233836.toml start acceptance test
    Finished dev [unoptimized + debuginfo] target(s) in 0.05s
     Running `target/debug/hello -c /tmp/app-2019-09-15-233836.toml start acceptance test`
+ run: cargo run -- -c /tmp/app-2019-09-15-233836-1.toml start
test start_with_config_and_args ... ok
    Finished dev [unoptimized + debuginfo] target(s) in 0.05s
     Running `target/debug/hello -c /tmp/app-2019-09-15-233836-1.toml start`
+ run: cargo run -- version
test start_with_config_no_args ... ok
    Finished dev [unoptimized + debuginfo] target(s) in 0.06s
     Running `target/debug/hello version`
test version_no_args ... ok

test result: ok. 5 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out

   Doc-tests hello

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out

[me@fedora01t hello]$

```