# efifs-blood

EFI filesystem probe and driver planner — blood edition.

> **Honest scope.** Upstream: ventoy/efifs (a fork of pbatard/EfiFs) ships read-only UEFI filesystem drivers derived from GRUB, for ~15 filesystems and 6 architectures.
> This is original clean-room code written for this repository. It does
> **not** produce `.efi` drivers, read files inside a filesystem, or replace EfiFs. A complete driver port means reimplementing GRUB's filesystem code against the UEFI driver model and testing in firmware/QEMU per architecture; that is not claimed here. Blood reads the whole image into memory; Rust seeks, so prefer Rust for large images.

## What it does

It can identify the filesystem(s) in a disk/partition image (FAT12/16/32, exFAT, NTFS, ext2/3/4, Btrfs, XFS, ISO9660, UDF, HFS/HFS+, APFS, EROFS, F2FS, JFS, SquashFS) from on-disk signatures, walk MBR/GPT partitions (Rust), and name the EfiFs driver an EFI shell would need with the exact `load`/`map -r` plan.

## Usage

```
efifs-blood probe <image> [arch] | plan <image> [arch] | drivers [arch]
efifs-blood --version
```

## Build and test

Blood 0.0.26 (early pre-alpha language), single `main.blood`.

```
blood check . && blood test . && blood build . --release -o efifs-blood
```

## Licence

GPL-3.0-or-later. See `LICENSE`. Not affiliated with the Ventoy project;
file formats and command layouts follow public documentation.
AI-generated, human-reviewed.
