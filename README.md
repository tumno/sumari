# sumari
`sumari` is a pragmatic, suckless bsd-like linux based operating system built around slackware's kernel + init scripts, netbsd userland tools (bmake, mtree), and a unified ports/binary package manager (`quill`) supporting both 64-bit (x86_64) and 32-bit (i686) x86 architectures
### why is it called sumari
`sumari` means fox in my language (ainu) and i really like foxes, that's it. it also follows a simple cvcvcv pattern so its memorable.
# !! a quick warning for now !!
its not really out yet but once it is i would still advise against daily driving it because i assume it'll be unstable for its early stages. sorry!
# and how does `quill` work?
`quill` is a zero-dependency package and ports manager written in strict POSIX `sh`. it bridges slackware's `pkgtools` and the SlackBuilds repo running natively on the NetBSD sh and suckless userland.
1. **sync:** clones or pulls the upstream SlackBuilds repository (along with custom OS port overlays) into `/usr/ports`.
2. **resolve:** parses the target package's `.info` metadata, recursively resolves `REQUIRES` build dependencies, downloads source tarballs to `/var/cache/quill/distfiles`, and verifies `MD5SUM` checksums.
3. **build:** symlinks cached sources into the port directory and executes the `.SlackBuild` script inside an isolated build environment (exposing GNU tool fallbacks only when a build script requires them) to produce a native `.txz`/`.tgz` archive.
4. **install:** hands the compiled package off to `upgradepkg --install-new` and tracks installed ports cleanly on the system!
### transactional rollbacks with hammer2

`sumari` defaults to the **HAMMER2** filesystem (ported from DragonFly BSD), giving every installation copy-on-write snapshots and PFS subvolumes out of the box. Before `quill` installs, upgrades, or removes any package, it automatically snapshots the root PFS so you can roll back broken updates cleanly.
**OpenZFS** is also supported as a replacement if you are more used to/prefer it.
# wayland support

because `sumari` pairs a BSD-style userland with a tuned linux (slackware), you get full upstream DRM/KMS, `evdev`/`libinput`, and modern GPU drivers out of the box without backporting graphics stacks to a BSD kernel.
 
* **no systemd/elogind:** sessions and input privileges are handled cleanly via `seatd` and slackware's classic `rc.d` init scripts.
* **x86_64 & i686:** works across modern 64-bit hardware as well as legacy 32-bit x86 machines with KMS-capable graphics.

## but what about x.org?

`sumari` focuses on Wayland (`neuswc`/`neuswld` is best, as well as wlroots too) by default so you don't have to carry a massive X server monolith just to draw windows, especially on modern KMS hardware.

that said, **x.org is not banned**. because `sumari` is built on slackware and `quill` pulls from SlackBuilds, you can still build and run a minimal X11 setup (`xorg-server`, `dwm`, `wmaker`, `cwm`, `st`... etc.) via ports if you need legacy X11 apps or older non-KMS GPUs—it just stays out of the base system and will run completely fine!!
