Prerequisites

```
apt install dpkg-dev devscripts equivs
```

Run the following command at a deb package directory (at the parent directory of `debian` directory).

```
mk-build-deps -i
```