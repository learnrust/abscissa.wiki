* Fedora OS info
```
[me@fedora01t ]$ cat /etc/redhat-release
Fedora release 30 (Thirty)
[me@fedora01t ]$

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
* Create a new command line app called hello

```
[me@fedora01t ~]$ abscissa new hell
     Created `hell` (application directory)
     Created new file: Cargo.toml
     Created new file: README.md
     Created new file: src/application.rs
     Created new file: src/bin/hell/main.rs
     Created new file: src/commands.rs
     Created new file: src/commands/start.rs
     Created new file: src/commands/version.rs
     Created new file: src/config.rs
     Created new file: src/error.rs
     Created new file: src/lib.rs
     Created new file: src/prelude.rs
     Created new file: tests/acceptance.rs
     Running git init hell
    Finished `hell` generated in 0.01s
[me@fedora01t ~]$

```