This is a personal reminder for when there is longer time between releases.

# ArchLinux
From build system:
```bash
cd keyleds   # or git clone ssh://aur@aur.archlinux.org/keyleds.git
vi PKGBUILD  # update version
updpkgsums PKGBUILD
makepkg --printsrcinfo >.SRCINFO
makepkg -si  # test build and install
git add -p
git commit -m 'Update for version x.x.x'
git push
```