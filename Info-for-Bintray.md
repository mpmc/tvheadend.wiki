Packages of Tvheadend for Debian-based distributions not currently supported by the main repo at https://bintray.com/tvheadend/

To get set-up, press the "Set me up" button for details.

---

Available from this repository:-

**Tvheadend 4.2.3**

* Raspbian Jessie - armhf
* Raspbian Stretch - armhf

**Tvheadend unstable**

* Raspbian Jessie - armhf
* Raspbian Stretch - armhf
* Debian Stretch and Sid - amd64 - **The main repo now supports Stretch, please use that instead. I'll continue to build them here too however.**
* Ubuntu Artful Aardvark - amd64

**Coming soon**

* Debian (and Armbian) Stretch - armhf

**Some notes**

* Debian Stretch and Sid packages are built using Travis-CI and Docker, thus there are no i386 builds. I'm looking at alternative solutions to overcome this. 

* Additionally the version numbering for Debian Stretch/Sid slightly differs to the main repo due to the fact that I'm using my own fork of Tvheadend master with commits for the build system. Rest assured there are no other changes, you can view the fork [here](https://github.com/mpmc/tvheadend/tree/travis).

* Raspbian builds are done on a Raspberry Pi 2 in a chroot using the main Tvheadend git repo. They are done manually to avoid potential issues.

**Help**

If you're struggling with this repo, e-mail me bintray@markclarkstone.co.uk, or come chat to me on Freenode, I'm mpmc in #hts.