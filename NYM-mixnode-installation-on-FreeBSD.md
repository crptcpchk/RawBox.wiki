# Prerequisites

1.0) If running on VMware platform _*optional_
```
pkg install open-vm-tools-nox11
```

1.1) Update the local package repository database & upgrade installed packages to their latest versions based on the updated package database
```
pkg update && pkg upgrade
```

1.2) To enable the Linux ABI at boot time, execute the following command:
```
sysrc linux_enable="YES"
```

1.3) Once enabled, it can be started without rebooting executing the following command:
```
service linux start
```

1.4) Install packages:
```
pkg install pkgconf nano curl jq git openssl libressl gmake gcc
```

1.5) Install Rust:
```
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

When you see next message, press "1":

![Screenshot 2024-02-05 215537](https://github.com/crptcpchk/RawBox/assets/94843482/41d14f99-ab4b-47e5-a534-0ff82a4fe25d)

1.6) Add the Rust binaries to your system PATH:
```
. "$HOME/.cargo/env"
```

1.7) Verify that Rust is installed by checking the version:
```
rustc --version
```

1.8) If needed, update rustup:
```
rustup update
```

# Download and build NYM binaries

2.1) Clone git:
```
git clone https://github.com/nymtech/nym.git
```

2.2) Go to `nym` folder:
```
cd nym
```

2.2.1) In case you haven't update git for a while:
```
git pull
```

2.3) Switch to `develop` branch

`develop` branch will most likely be incompatible with deployed public networks, but for now `master` branch uses `boringtun` which doesn't build on FreeBSD and ends up with _error E0599_.
```
git checkout develop
```

2.4) Build your binaries:
```
cargo build --release
```