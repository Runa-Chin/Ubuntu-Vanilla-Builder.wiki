## So, what we do at first building time ?

In first time, what we need to build is host with running any Debian-based Linux distros for doing build work. Make sure you had enough memory space and Internet connection. After sure had enough memory and had Internet Connection, install the required dependency on your Debian-based systems.

```sh
sudo apt-get install binutils debootstrap squashfs-tools xorriso grub-pc-bin grub-efi-amd64-bin mtools
```

After you install the required dependency to build, make an folder first. Then, make an subfolder inside primary folder for building later

```sh
mkdir $HOME/ubuntu-vanilla-devel && mkdir $HOME/ubuntu-vanilla-devel/chroot && mkdir $HOME/ubuntu-vanilla-devel/image
```

## After install an required dependency build and making an folder, what's next to do ?

After do the first kit to do, you need to create an bootstrap on `chroot` subfolder and configure an external mountpoint. But, for first time on bootstrap we using LTS base first, than later configure an APT repository into Devel build. So, you need to make an bootstrap point like this below.

```sh
sudo debootstrap --arch=amd64 --variant=minbase noble $HOME/ubuntu-vanilla-devel/chroot http://archive.ubuntu.com/ubuntu/
```

Yeah, after you had making new bootstrap, you need to configure an external mountpoint for accessing Chroot environment later. It's easy, you need to enter this command below and it's automatically mounted after you Enter the command.

```sh
sudo mount --bind /dev $HOME/ubuntu-vanilla-devel/chroot/dev && sudo mount --bind /run $HOME/ubuntu-vanilla-devel/chroot/run
```


