================================================================================
dav1d-native-tools/unstripped - the durable home for pre-strip binaries
================================================================================

UNLIKE output/, THIS FOLDER IS COMMITTED. It exists so the unstripped mate of
every binary shipped in the package survives the machine it was built on
(../output/ is git-ignored and disposable). These files are needed for crash
triage: a stripped release binary in a crash dump can only be symbolised from
its unstripped twin. Nothing here is shipped, and nothing here is an input to
any build or pack step.

One folder per runtime identifier, mirroring runtimes/<rid>/native/ in the
package tree:

  <rid>/libdav1d.so       the pre-strip ELF (Linux and Android)
  <rid>/libdav1d.dylib    the pre-strip Mach-O (macOS)
  <rid>/libdav1d.dylib.dSYM/
                          the macOS debug-symbol bundle

Verify any file two ways:

  1. sha256 matches the "SHA256 unstripped" line of that RID's entry in
     ../BUILD-PROVENANCE.txt (and SHA256SUMS beside this file).
  2. Linux and Android: the GNU build-id equals the shipped binary's -
        readelf -n <here>/libdav1d.so
        readelf -n ../../src/CodeBrix.VideoPlayback.Dav1d/runtimes/<rid>/native/libdav1d.so
     macOS: the LC_UUID equals the shipped dylib's (dwarfdump --uuid).

Build-ids of the stored Linux binaries (the dav1d 1.5.5 rebuilds of 2026-12-22
UTC; each verified equal to its shipped twin's on 2026-12-22):

  linux-x64      971b844c5694d1ef34f3e29b777a397455defe64
  linux-arm64    3ddda1f6f4b449d43879bac56f16a3b5928235b1
  linux-riscv64  e34496d0319bc1f164ac3339485d1a032f882790

Build-ids of the Android binaries (the dav1d 1.5.5 rebuilds of 2026-12-22 UTC;
each verified equal to its shipped twin's on 2026-12-22; each unstripped binary
includes DWARF debug information):

  android-arm64  3588e541be825dc7a2f6fdea112c95ea7a943d53
  android-x64    e9fd89cf2d52c4fef6f96f1098c07d34f2cd64d0

LC_UUIDs of the stored macOS slices (the dav1d 1.5.5 rebuilds adopted
2026-12-22; each verified equal to its shipped twin's and its .dSYM's that day;
they replace the 2026-11-15 builds, 925C13BD-... and C60E7725-...):

  osx-arm64      6DDF1051-9C8D-3E38-9472-E8A5DA71B78C
  osx-x64        47707F0E-BD7B-3F84-8E19-0CF54F0320B2

For each RID the unstripped dylib, its .dSYM and the shipped
runtimes/<rid>/native/libdav1d.dylib all print that one UUID, and the dylib's
sha256 matches its ../BUILD-PROVENANCE.txt "SHA256 unstripped" line.

IMPORTANT for osx-x64: that build is not byte-reproducible (two legitimate
LC_UUID variants - see its BUILD-PROVENANCE entry). The copy stored here is the
SAME build that was adopted into runtimes/osx-x64/native/, proven by the
matching LC_UUID above. A fresh rebuild's unstripped output may carry the other
UUID; it would not match the shipped binary and would be useless for triage, so
it must never be substituted for the file stored here.

WINDOWS - nothing to store, by design
--------------------------------------------------------------------------------
The win-x64 and win-arm64 release builds emitted no debug information at all
("Debug symbols: none" in both BUILD-PROVENANCE entries; --buildtype=release
asks MSVC/clang-cl for none, and PE symbols live in a separate .pdb rather
than in a strippable section). The shipped DLLs are the only build products.
If Windows symbols are ever wanted, the windows/ build scripts must be changed
to request debug info first; there is no existing artifact to adopt.

THE RULE
--------------------------------------------------------------------------------
Whenever a newly built binary is adopted into runtimes/<rid>/native/, its
unstripped mate from the same build lands here in the same commit, and
SHA256SUMS is extended. A binary here that no longer matches the shipped one's
build-id/LC_UUID is stale and must be replaced, never kept alongside.
================================================================================
