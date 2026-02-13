# Schengen

Schengen is a Synergy/Deskflow-compatible implementation written in Rust that enables
keyboard and mouse sharing across multiple computers. This project currently
supports Linux using portals and libei but it is compatible with clients and
servers from other projects (tested against Deskflow, anyway).

The repositories that matter are:
- [schengen](https://github.com/schengen-project/schengen) for the protocol implementation
- [schengen-server](https://github.com/schengen-project/schengen-server) for a synergy-compatible server
- [schengen-client](https://github.com/schengen-project/schengen-client) for a client that can connect to this server
- [schengen-debugger](https://github.com/schengen-project/schengen-debugger) for a protocol debugger


## Building 

This is a standard Rust workspace. You need Rust toolchain (rustc, cargo) installed, see the 
Rust documentation for details.

The easiest way to work on schengen is to set up a local workspace with the
`schengen` crate and the binaries you're hacking on:

```bash
git clone https://github.com/schengen-project/schengen
git clone https://github.com/schengen-project/schengen-client

# Write a workspace file
cat > CARGO.toml <<EOF
[workspace]
resolver = "2"
members = [
    "schengen",
    "schengen-client",
]

[patch.crates-io]
schengen = { path = "schengen" }

EOF
```

And then build with

```bash
cargo build

# For better performance
cargo build --release

# Install all binaries
cargo install --path schengen-client
cargo install --path schengen-server

# And run it
cargo run schengen-client <args>
```

## Running the Client

Prefix `cargo run` to the below commands to run from the repo.

Connect to a Synergy/Deskflow server (default port: 24801):

```bash
# Using the server's IP address
schengen-client --verbose 192.168.1.100

# Using a hostname
schengen-client --verbose my-server.local
```

## Running the Server

Prefix `cargo run` to the below commands to run from the repo.

```bash
schengen-server --verbose
```

