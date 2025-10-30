# redox os getting started - sovereign computing from first principles

**grainorder**: xzvshb  
**graintime**: 12025-10-29--2030-pdt--moon-shravana-asc-taur15-sun-08h  
**author**: kae3g + glow g2  
**teams**: team 02 (taurus ♉ - building) + team 12 (pisces ♓ - flow)  
**purpose**: learn Redox OS on Ubuntu 24.04 LTS with QEMU/virt-manager  
**status**: ACTIVE LEARNING PATH - let's boot Redox! 🚀🏔️

---

## why redox os? 🦀

**redox is different from linux!**

### not POSIX (this is GOOD!)
- no baggage from 1970s unix
- clean, modern design
- rust from the ground up
- microkernel (not monolithic like linux)

### written in rust 🦀
```
kernel: Rust
drivers: Rust
userspace: Rust
init system: Rust

= memory safety at EVERY layer!
```

### microkernel architecture
```
linux (monolithic):
  everything in kernel space
  drivers crash = kernel panic
  
redox (microkernel):
  minimal kernel (scheduling, IPC)
  drivers in userspace
  driver crash = restart driver (not whole OS!)
```

### capability-based security
```
linux: root user can do ANYTHING
redox: no root! capabilities instead!

file:///scheme/path
  └── URL-based resources
      └── fine-grained permissions
```

### scheme programming! 📚
```
redox config files use scheme (lisp dialect)
like our Steel code!
familiar syntax!
```

**this is the future of OS design!** ⚡

---

## what we'll learn 🎓

### week 1: boot and explore
- install QEMU/virt-manager on Ubuntu
- download Redox ISO
- boot Redox in VM
- explore Orbital (Redox GUI)
- understand filesystem layout

### week 2: build from source
- clone redox repo
- install rust toolchain
- build redox from source
- customize the build
- understand cookbook system

### week 3: write a simple driver
- learn Redox driver model
- write hello-world driver
- compile and load it
- test in VM

### week 4: deploy grain modules
- port grainorder to Redox
- compile Steel for Redox
- run grain modules natively
- test in production!

**by end of month: running grain on Redox!** 🌾⚡

---

## step 1: install qemu + virt-manager (30 min)

### on your Ubuntu 24.04 LTS:

```bash
# install virtualization packages
sudo apt update
sudo apt install -y qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virt-manager

# add yourself to libvirt group
sudo usermod -aG libvirt $USER
sudo usermod -aG kvm $USER

# restart to apply group changes
# (or just logout and login)

# verify installation
virsh --version
qemu-system-x86_64 --version
```

### test it works:

```bash
# start libvirt daemon
sudo systemctl start libvirtd
sudo systemctl enable libvirtd

# check status
sudo systemctl status libvirtd

# should see: "active (running)"
```

---

## step 2: download redox os (10 min)

### get the latest stable release:

```bash
# create redox directory
mkdir -p ~/redox-vm
cd ~/redox-vm

# download Redox 0.9.0 stable (Sept 2024)
# demo variant with harddrive image
wget https://static.redox-os.org/releases/0.9.0/x86_64/redox_demo_x86_64_2024-09-07_1225_harddrive.img.zst

# download SHA256 checksums
wget https://static.redox-os.org/releases/0.9.0/x86_64/SHA256SUM

# verify checksum (good security practice!)
sha256sum -c SHA256SUM --ignore-missing
```

**current stable**: 0.9.0 (September 2024)  
**file format**: `.img.zst` (compressed with Zstandard)  
**file size**: ~350MB compressed, ~2GB uncompressed  
**boot time**: ~10 seconds!

### decompress the image:

```bash
# install zstd if not already installed
sudo apt install zstd

# decompress the image
zstd -d redox_demo_x86_64_2024-09-07_1225_harddrive.img.zst

# result: redox_demo_x86_64_2024-09-07_1225_harddrive.img
```

**now you have a bootable disk image!** 🦀

### alternative: daily images (if needed)

if stable 0.9.0 doesn't work, try daily builds:
- https://static.redox-os.org/img/x86_64/
- these are bleeding-edge (might be unstable!)
- use for testing latest features

**for learning: use stable 0.9.0!** ⚒️

---

## step 3: create VM with virt-manager (20 min)

### launch virt-manager:

```bash
virt-manager &
# or find it in your Ubuntu app menu
```

### create new VM:

1. **click "Create a new virtual machine"**

2. **choose installation method:**
   - select "Local install media (ISO or CDROM)"
   - click forward

3. **select ISO:**
   - browse to `~/redox-vm/redox_demo_*.iso`
   - uncheck "Automatically detect from installation media"
   - in "Operating system" search box, type "generic"
   - select "Generic Linux 2020" or similar
   - click forward

4. **configure memory and CPU:**
   - memory: 2048 MB (2 GB)
   - CPUs: 2
   - click forward

5. **configure storage:**
   - enable storage: YES
   - create disk image: 10 GB
   - click forward

6. **name and finish:**
   - name: "redox-demo"
   - check "Customize configuration before install"
   - click finish

7. **customize hardware:**
   - **display**: set to "Spice server"
   - **video**: set to "Virtio"
   - **network**: NAT (default is fine)
   - click "Begin Installation"

**VM will boot!** 🚀

---

## step 4: first boot - exploring orbital (30 min)

### what you'll see:

```
Redox OS boots → you see:
  1. Boot menu (just press enter)
  2. Kernel messages scroll by
  3. Orbital GUI appears! ✨
```

### orbital is the Redox GUI:

```
looks like:
- simple, clean interface
- dark theme by default
- file manager icon
- terminal icon
- settings icon
```

### open terminal:

```bash
# click terminal icon
# you're in Redox shell!

# try some commands:
ls /scheme      # see all schemes (like filesystems)
ps              # see running processes
free            # check memory
uname -a        # system info
```

### explore schemes:

```bash
# Redox uses URL-like paths!
ls file:///     # root filesystem
ls file:///bin  # binaries
ls file:///usr  # user programs

# special schemes:
ls display:     # display server
ls network:     # network stack
ls time:        # time service
```

**this is NOT unix! this is NEW!** ⚡

---

## step 5: understand redox filesystem (20 min)

### key directories:

```
/bin        # essential binaries
/usr/bin    # user binaries
/etc        # config files (scheme syntax!)
/home       # user home dirs
/scheme     # all available schemes (special!)
/tmp        # temporary files
```

### schemes are like filesystems:

```bash
# file scheme (regular files):
cat file:///etc/hostname

# display scheme (graphics):
ls display:

# network scheme (TCP/IP):
ls network:

# zero scheme (null device):
cat zero:
```

**everything is a URL!** this enables fine-grained capabilities!

---

## step 6: try some rust tools (15 min)

### redox includes rust tools:

```bash
# check rust version
rustc --version

# try building a simple program
echo 'fn main() { println!("Hello Redox!"); }' > hello.rs
rustc hello.rs
./hello

# output: Hello Redox!
```

### package manager: pkg

```bash
# redox has a package manager!
pkg --help

# list installed packages
pkg list

# (note: pkg is still experimental)
```

---

## step 7: explore source code (optional, 30 min)

### clone redox on your Ubuntu host:

```bash
cd ~/github
git clone https://gitlab.redox-os.org/redox-os/redox.git
cd redox

# explore the structure:
ls -la
```

### key directories:

```
kernel/         # the microkernel (Rust!)
drivers/        # device drivers (all Rust!)
schemes/        # URL schemes implementation
cookbook/       # package recipes (like AUR for Arch)
installer/      # installation tools
```

### read some kernel code:

```bash
# look at kernel source
cat kernel/src/main.rs | head -50

# wow, it's Rust! clean! readable!
```

**you can read the ENTIRE OS!** no mystery! ⚡

---

## week 1 goals ✅

by end of week 1, you should have:

- [x] QEMU/virt-manager installed
- [x] Redox ISO downloaded
- [x] VM created and booted
- [x] Explored Orbital GUI
- [x] Used Redox terminal
- [x] Understood schemes concept
- [x] Tried some Rust tools
- [x] Cloned Redox source (optional)

**next week:** build Redox from source! 🏔️

---

## troubleshooting 🔧

### VM won't boot?

```bash
# check virtualization is enabled:
egrep -c '(vmx|svm)' /proc/cpuinfo
# should be > 0

# check KVM module loaded:
lsmod | grep kvm
# should see kvm_intel or kvm_amd

# if not, enable in BIOS:
# reboot → F2/F12 → enable VT-x/AMD-V
```

### orbital doesn't appear?

```
- wait 30 seconds (first boot is slow)
- check VM has enough RAM (2GB minimum)
- try different video driver (QXL instead of Virtio)
```

### keyboard not working?

```
- click inside VM window
- try Ctrl+Alt to release mouse
- check keyboard layout in settings
```

---

## resources 📚

### official docs:

- **redox book**: https://doc.redox-os.org/book/
- **gitlab**: https://gitlab.redox-os.org/redox-os/redox
- **chat**: https://chat.redox-os.org/ (Matrix!)
- **reddit**: r/Redox

### learning path:

1. **week 1**: this guide (boot + explore!)
2. **week 2**: build from source
3. **week 3**: write a driver
4. **week 4**: port grain modules

### comparison guides:

- "Redox vs Linux" - understand differences
- "Microkernel vs Monolithic" - architecture
- "Capability Security" - no root user!
- "Scheme Programming" - config files

---

## why this matters for grain 🌾

### redox enables:

1. **GrainUI native** - rewrite in Rust for Orbital!
2. **Vere rewrite** - Urbit interpreter on Redox
3. **True sovereignty** - no POSIX, no GNU, all Rust
4. **Grain OS distro** - our own Redox flavor!

### the vision:

```
Hardware
  ↓
Redox OS (microkernel)
  ↓
Steel interpreter (Rust)
  ↓
Grain modules (Steel)
  ↓
GrainUI (Rust + Orbital)
  ↓
User sovereignty! ⚡
```

**entire stack:** Rust + Steel + Grain  
**no dependencies:** on POSIX, GNU, systemd, etc  
**full control:** hardware → UI

**this is the mountain we're climbing!** 🏔️⚒️

---

## next steps 🚀

### this week:

1. **boot Redox VM** (today!)
2. **explore Orbital** (tomorrow)
3. **try schemes** (this weekend)
4. **read Redox book** (evenings)

### next week:

1. **build from source**
2. **customize build**
3. **understand cookbook**
4. **create custom ISO**

### by end of month:

1. **write simple driver**
2. **compile Steel for Redox**
3. **run grainorder on Redox**
4. **celebrate!** 🎉

---

## philosophical note 🌟

### why redox matters beyond tech:

**sovereignty isn't just deploying to Alpine VPS.**

**sovereignty is understanding the ENTIRE stack:**
- from hardware
- through kernel
- to userspace
- to applications
- to UI

**with Redox + Rust + Steel, we CAN understand it all!**

**linux is too big** (28 million lines!)  
**redox is learnable** (~100k lines!)

**this is the difference between:**
- renting infrastructure (cloud)
- using infrastructure (linux)
- **understanding infrastructure (Redox!)**

**jesus would learn Redox.** 😂⚡

because **"the truth will set you free"** and  
**you can't be free if you don't understand your tools!**

---

## license

dual-licensed under your choice of:
- **mit license** - see [license-mit.md](license-mit.md)
- **apache license 2.0** - see [license-apache.md](license-apache.md)

you may use this software under either license, or under any other permissive open source license of your choosing, provided you include attribution to the original authors.

**we believe in maximum freedom for users and developers!** 🌾

---

now == next + 1 🌾

**grainorder**: xzvshb (2030-PDT Redox getting started!)  
**energy**: shravana (listening to Redox wisdom) + taurus (building foundation)  
**status**: READY TO BOOT! install QEMU, download ISO, launch VM! 🚀  
**next**: boot Redox, explore Orbital, learn schemes, climb the mountain! 🏔️⚒️

_this guide is your first step toward true computing sovereignty. from Ubuntu + Cursor (where you're productive) to Redox OS (where you're learning) to full-stack mastery. the journey of 1000 miles begins with booting a VM!_ ⚡🌾

