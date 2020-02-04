When building QEmu from source, you must first run 'configure' to set up the build. This script is not documented, so I've accumulated some info here.

I don't know what the recommended config options are, but I use this:

`./configure --enable-hax --enable-membarrier --enable-spice --enable-libusb --enable-gnutls --enable-gcrypt`

REQ = Build requirements

## Optional Features
_Optional features, enabled with --enable-FEATURE and disabled with --disable-FEATURE, default is enabled if available:_
* user - supported user emulation targets
* linux-user - all linux usermode emulation targets
* bsd-user - all BSD usermode emulation targets
* docs - build documentation
* guest-agent = build the QEMU Guest Agent
  * [Docs](https://wiki.qemu.org/Features/GuestAgent) "Implement support for QMP commands and events that terminate and originate respectively within the guest using an agent built as part of QEMU."
* guest-agent-msi = build guest agent Windows MSI installation package
* pie - Position Independent Executables
* modules - modules support (non-Windows)
* debug-tcg - TCG debugging (default is disabled)
* debug-info - debugging information

* sparse = sparse checker
  * [Ref](https://lists.gnu.org/archive/html/qemu-devel/2008-10/msg00275.html) "This adds support for running the sparse checker during the build process.  Left it off by default for now, build becomes very noisy with sparse checking turned on as it has to complain alot (partly even in the system headers!).  The qemu code base needs quite some cleanups before we should consider turning it on by default."

* gnutls = GNUTLS cryptography support
  * Use GnuTLS for VNC and other things.
* nettle = nettle cryptography support
  * Crypto support via the nettle library. This _should_ include XTS, but doesn't on my system.
* crypto-afalg = Linux AF_ALG crypto backend driver
  * Better crypto performance, but only in some cases.
* gcrypt = libgcrypt cryptography support
  * REQ libgcrypt20-dev
  * Looks like it adds support for crypto CPU instructions. Was actually mandatory in earlier versions.
*   auth-pam        PAM access control

* sdl = SDL UI
  * REQ libsdl2-dev
  * [Ref](https://askubuntu.com/a/1146727) "SDL was becoming more and more unsupportable. The old 1.2 got out of date and many projects had various bugs adopting the newer 2.0 (that happened to QEMU). So after Ubuntu 18.04 Ubuntu (and Debian) we switched away from it. These days SDL isn't even in main anymore. The alternative graphical backend - that also mostly works much better and gets more usage/fixes is GTK."
* sdl-image = SDL Image support for icons
  * REQ libsdl2-image-dev

* gtk = gtk UI
  * Preferred over SDL
* vte = vte support for the gtk UI
  * REQ vte-devel
  * [Ref](https://wiki.qemu.org/Hosts/Linux) for access to QEMU monitor and serial/console devices via the GTK interface
* curses = curses UI

*   iconv           font glyph conversion support
*   vnc             VNC UI support
*   vnc-sasl        SASL encryption for VNC server
*   vnc-jpeg        JPEG lossy compression for VNC server
*   vnc-png         PNG compression for VNC server
*   cocoa           Cocoa UI (Mac OS X only)
*   virtfs          VirtFS
* mpath = Multipath persistent reservation passthrough
  * Something to do with "one blockdevice is specified which serves as a backing device for two (or several) SCSI disks"
*   xen             xen backend driver support
*   xen-pci-passthrough    PCI passthrough support for Xen
*   brlapi          BrlAPI (Braile)
*   curl            curl connectivity
* membarrier = membarrier system call (for Linux 4.14+ or Windows)
  * [Patch](https://lists.gnu.org/archive/html/qemu-devel/2018-03/msg02748.html) "Actually enable the global memory barriers if supported by the OS. Because only recent versions of Linux include the support, they are disabled by default.  Note that it also has to be disabled for QEMU to run under Wine."
*   fdt             fdt device tree
*   bluez           bluez stack connectivity
*   kvm             KVM acceleration support
* hax = HAX acceleration support
  * Support Intel HAXM
  * [Tutorial](https://www.qemu.org/2017/11/22/haxm-usage-windows/)
* hvf = Hypervisor.framework acceleration support
  * Enable support for host qemu to use macOS's Hypervisor.framework (essentially KVM for Macs)
*   whpx            Windows Hypervisor Platform acceleration support
  * Enable support for host qemu to use Windows Hypervisor Platform (WHPX).
* rdma = Enable RDMA-based migration
  * [Docs](https://wiki.qemu.org/Features/RDMALiveMigration) "RDMA helps make your migration more deterministic under heavy load because of the significantly lower latency and higher throughput over TCP/IP."
  * REQ Infiniband or OpenFabrics
* pvrdma = Enable PVRDMA support
  * REQ rdma above
*   vde             support for vde network
*   netmap          support for netmap network
*   linux-aio       Linux AIO support
*   cap-ng          libcap-ng support
*   attr            attr and xattr support
*   vhost-net       vhost-net kernel acceleration support
*   vhost-vsock     virtio sockets device support
*   vhost-scsi      vhost-scsi kernel target support
*   vhost-crypto    vhost-user-crypto backend support
*   vhost-kernel    vhost kernel backend support
*   vhost-user      vhost-user backend support
* spice
  * REQ libspice-protocol-dev libspice-server-dev
  * Enable built-in SPICE server.
*   rbd             rados block device (rbd)
* libiscsi = iscsi support
  * REQ libiscsi-dev
* libnfs = nfs support
  * REQ libnfs-dev
*   smartcard       smartcard support (libcacard)
* libusb = libusb (for usb passthrough)
  * REQ libusb-1.0-0-dev libusbredirparser-dev
*   live-block-migration   Block migration in the main migration stream
* usb-redir = usb network redirection support
  * Auto enabled if libusb enabled.
*   lzo             support of lzo compression library
*   snappy          support of snappy compression library
* bzip2 = support of bzip2 compression library
  * for reading bzip2-compressed dmg images
* lzfse = support of lzfse compression library
  * for reading lzfse-compressed dmg images
* seccomp = seccomp support
  * Enable support for seccomp enhanced security.
* coroutine-pool = coroutine freelist (better performance)
  * [Description](http://blog.vmsplice.net/2014/01/coroutines-in-qemu-basics.html)
  * Co-routines are used internally; this helps performance.
*   glusterfs       GlusterFS backend
*   tpm             TPM support
*   libssh          ssh block device support
*   numa            libnuma support
*   libxml2         for Parallels image format
*   tcmalloc        tcmalloc support
*   jemalloc        jemalloc support
*   avx2            AVX2 optimization support
*   replication     replication support
*   opengl          opengl support
*   virglrenderer   virgl rendering support
*   xfsctl          xfsctl support
*   qom-cast-debug  cast debugging support
*   tools           build qemu-io, qemu-nbd and qemu-img tools
*   vxhs            Veritas HyperScale vDisk backend support
*   bochs           bochs image format support
*   cloop           cloop image format support
*   dmg             dmg image format support
*   qcow1           qcow v1 image format support
*   vdi             vdi image format support
*   vvfat           vvfat image format support
*   qed             qed image format support
*   parallels       parallels image format support
*   sheepdog        sheepdog block driver support
*   capstone        capstone disassembler support
*   debug-mutex     mutex debugging support
*   libpmem         libpmem support
*   xkbcommon       xkbcommon support
