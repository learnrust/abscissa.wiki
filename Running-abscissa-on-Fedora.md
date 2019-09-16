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
* Install the binary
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
* Running test case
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