## Install dependencies

Thunderbird is built against the [Freedesktop SDK](https://gitlab.com/freedesktop-sdk/freedesktop-sdk),
to install it, one should follow these steps:

```shell
$ flatpak --user remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
$ flatpak --user install flathub org.freedesktop.Platform/x86_64/19.08
$ flatpak --user install flathub org.freedesktop.Sdk/x86_64/19.08
```

## Flatpak builder

`flatpak-builder` can be installed as a flatpak, this provides the benefit of
having a possibly more up-to-date version of `flatpak-builder`. To install,
follow these steps:

```shell
$ flatpak --user install flathub org.flatpak.Builder
```

To make compilation smoother, we use `make`, which can be installed from your package manager.

## Compiling the flatpak

First thing you'll wan to do if you haven't already, is clone the repo:

`git clone https://github.com/flathub/org.mozilla.Thunderbird.git`

Then `cd org.mozilla.Thunderbird` and `make` or `make FLATPAK_BUILDER="flatpak run org.flatpak.Builder"`.