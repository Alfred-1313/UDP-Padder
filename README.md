# UDP Padder for BackPack

<!-- backpack-udp-padder-release-repository -->

Linux amd64 releases of the supplied UDP Padder and Depadder pair. BackPack
verifies both executable checksums and the detached Ed25519 signature before
activating a release.

The executables match the supplied files byte for byte. BackPack starts them
for its UDP Padder reverse transport. The Depadder can remove a trailing
ASCII X from the original payload.

[BackPack](https://github.com/Alfred-1313/BackPack) ? [Releases](../../releases)
