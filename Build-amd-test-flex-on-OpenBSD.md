Build and test on OpenBSD

- Checkout
- Install
  - autoconf-2.69p1
  - automake-1.15
  - libtool-2.4.2p0
  - m4
  - gmake
  - bash
    - Create symlink /bin/bash to /usr/local/bin/bash
- Set environments
  - AUTOCONF_VERSION=2.69
  - AUTOMAKE_VERSION=1.15
  - M4=gm4
  - MAKE=gmake
- Run autogen.sh
- Run configure
- Run gmake
- Run gmake check