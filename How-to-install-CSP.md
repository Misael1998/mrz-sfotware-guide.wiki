# Installing CSP

## Download CSP repository

`git clone https://github.com/libcsp/libcsp.git`

## Configure, build and CSP with the waf tool

### Configure CSP

`./waf configure --with-os=posix --install-csp`

### Build CSP

`./waf build --with-os=posix --install-csp`

### Install CSP

`./waf install --with-os=posix --install-csp`

## Build CSP examples

`./examples/buildall.py`