## Installing Bluejeans on Ubuntu

```bash
sudo apt install alien
sudo alien --scripts bluejeans-VERSION.rpm
sudo dpkg -i bluejeans-VERSION.deb

sudo apt install libudev-dev
sudo ln -s /lib/x86_64-linux-gnu/libudev.so /lib/x86_64-linux-gnu/libudev.so.0

/opt/bluejeans/bluejeans-bin
```

