When building QEmu from source, you must first run 'configure' to set up the build. This script is not documented, so I've accumulated some info here.

REQ = OS package required to build this feature

## Optional Features
* user - supported user emulation targets
* linux-user - all linux usermode emulation targets
* bsd-user - all BSD usermode emulation targets
* docs - build documentation
* guest-agent - build the QEMU Guest Agent
* guest-agent-msi - build guest agent Windows MSI installation package
* pie - Position Independent Executables
* modules - modules support (non-Windows)
* debug-tcg - TCG debugging (default is disabled)
* debug-info - debugging information

* sparse - sparse checker
  * [Ref](https://lists.gnu.org/archive/html/qemu-devel/2008-10/msg00275.html) "This adds support for running the sparse checker during the build process.  Left it off by default for now, build becomes very noisy with sparse checking turned on as it has to complain alot (partly even in the system headers!).  The qemu code base needs quite some cleanups before we should consider turning it on by default."

*   gnutls          GNUTLS cryptography support
*   nettle          nettle cryptography support
*   gcrypt          libgcrypt cryptography support
*   auth-pam        PAM access control
* sdl - SDL UI
  * REQ libsdl2-dev
  * [Ref](https://askubuntu.com/a/1146727) "SDL was becoming more and more unsupportable. The old 1.2 got out of date and many projects had various bugs adopting the newer 2.0 (that happened to QEMU). So after Ubuntu 18.04 Ubuntu (and Debian) we switched away from it. These days SDL isn't even in main anymore. The alternative graphical backend - that also mostly works much better and gets more usage/fixes is GTK."
* sdl-image - SDL Image support for icons
  * REQ libsdl2-image-dev
* gtk - gtk UI
  * Preferred over SDL, enabled by default.
*   vte             vte support for the gtk UI
  * REQ vte-devel
  * [Ref](https://wiki.qemu.org/Hosts/Linux) for access to QEMU monitor and serial/console devices via the GTK interface
*   curses          curses UI
*   iconv           font glyph conversion support
*   vnc             VNC UI support
*   vnc-sasl        SASL encryption for VNC server
*   vnc-jpeg        JPEG lossy compression for VNC server
*   vnc-png         PNG compression for VNC server
*   cocoa           Cocoa UI (Mac OS X only)
*   virtfs          VirtFS
*   mpath           Multipath persistent reservation passthrough
*   xen             xen backend driver support
*   xen-pci-passthrough    PCI passthrough support for Xen
*   brlapi          BrlAPI (Braile)
*   curl            curl connectivity
*   membarrier      membarrier system call (for Linux 4.14+ or Windows)
*   fdt             fdt device tree
*   bluez           bluez stack connectivity
*   kvm             KVM acceleration support
*   hax             HAX acceleration support
*   hvf             Hypervisor.framework acceleration support
*   whpx            Windows Hypervisor Platform acceleration support
*   rdma            Enable RDMA-based migration
*   pvrdma          Enable PVRDMA support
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
*   spice           spice
*   rbd             rados block device (rbd)
*   libiscsi        iscsi support
*   libnfs          nfs support
*   smartcard       smartcard support (libcacard)
*   libusb          libusb (for usb passthrough)
*   live-block-migration   Block migration in the main migration stream
*   usb-redir       usb network redirection support
*   lzo             support of lzo compression library
*   snappy          support of snappy compression library
*   bzip2           support of bzip2 compression library
*                   (for reading bzip2-compressed dmg images)
*   lzfse           support of lzfse compression library
*                   (for reading lzfse-compressed dmg images)
*   seccomp         seccomp support
*   coroutine-pool  coroutine freelist (better performance)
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
*   crypto-afalg    Linux AF_ALG crypto backend driver
*   capstone        capstone disassembler support
*   debug-mutex     mutex debugging support
*   libpmem         libpmem support
*   xkbcommon       xkbcommon support
