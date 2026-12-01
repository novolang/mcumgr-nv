# Changelog

All notable changes to mcumgr-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.2.3 — 2026-12-02

### Changed

- The dependency range of crc-nv is `^0.2.0`, that of novoboot is `^0.2.3` and that of novofs is `^0.3.4`, the releases that ask for it: one version of crc-nv is built into a program, so the three ranges move together.  `smpdata` calls `crc.crc32c_start`, `crc.crc32c_step` and `crc.crc32c_finish`, which crc-nv 0.2.0 keeps.  No signature and no answer changes.
- The device image of `tests/embedded_probe.nv` is 53,940 bytes with crc-nv 0.2.0, the same as with crc-nv 0.1.7 and 0.1.8, and 16 bytes more than the 53,924 bytes with crc-nv 0.1.6.  No function changes its size; the 16 bytes are padding between functions, since the CRC-32C table function lives in the module `crcbits` from crc-nv 0.1.7 on.  Calling `crcbits` directly from `smpdata` gives the same 53,940 bytes.

## 0.2.2 — 2026-12-02

### Changed

- The sources are what `novo fmt` prints: 21 files of `src/`, `tests/` and the programs of `examples/` change in layout only.  No signature, effect row or answer changes.  A device image differs from the one of 0.2.1 by at most 16 bytes, the source positions the compiler writes into its checks, which move with the lines.
- The `use` lines that named a module the file never reads are gone from the `src/` modules `smpflash` and `smprd`, from the programs `examples/nrf52840_usb/src/{cdcport,main}.nv` and from three suites.
- The public constants `smpdata.HEAD_BLOCK_SIZE`, `HEAD_BLOCK_COUNT` and `HEAD_RECORD_START` and `smpflash.RAM_BLOCKS`, `RAM_PAGE` and the function `smpflash.remount_count` carry a doc comment, which `APIDOC.md` lists.  `APIDOC.md` is generated again, and lists `smprd`.

### Added

- `tests/release_tests.nv`, three cases: `smpdata.release` ends a data upload in progress and gives the volume back, leaves an upload of the firmware alone and does nothing when no data upload is in progress; `smpimg.upload_offset` answers the offset the server expects next, with `match` once the image is whole.  Every public function of the package is named by a test.

## 0.2.1 — 2026-11-27

- `examples/nrf52840_external/`: the program of `examples/nrf52840_device.nv` as a project whose `[flash]` table puts the data region on the
  MX25R6435F beside the nRF52840 (`data = { device = "mx25r6435f", start = 0x400000, bytes = 0x40000 }`), for a toolchain that has the
  form.  No module of the package changes.
- `examples/nrf52840_staged/`: the same program as a project whose `[flash]` table is the staged layout: slot A is every page of the chip's flash
  above the bootloader and the status region, and the update and the backup of slot A are ranges of the MX25R6435F.  The slot writer, `list` and
  `image test` act on the staged range as on slot B, since the toolchain gives `slot_b` its address in the window the chip maps the part at; the
  program starts the part with one call of `hal.boot.unit_bytes`.  No module of the package changes.

- `examples/nrf52840_usb/`: the staged program with its serial line on the chip's own USB port.  `src/cdcport.nv` implements `SmpPort` over a
  CDC-ACM function (usb-nv's `usbacm` over its `usbnrf` driver for the USBD), the host sees `/dev/ttyACMn` of 1209:0001 "nRF52840 SMP", and
  `novo update --serial /dev/ttyACMn` reaches it; the debug probe's serial port carries nothing.  No module of the package changes.
- The README example and the programs of `examples/` call `smpsess.feed`, `smpsess.feed_with`, `hal.boot.unit_bytes` and the `usbdev`
  descriptor functions without a binding.  The `let _ =` stays before the last call of a `match` arm or of a function with no return type,
  and before a `push` that answers `Result<Unit, Full>`, each with a comment where the buffer has room for the byte.  No module of the
  package changes.

## 0.2.0 — 2026-11-15

- The file group has a table of device files, looked up before the volume: `smpfs.DeviceFiles`, `NoDeviceFiles` and `Devices`, which puts a table
  before any `FileStore`.  `smprd.RdFile` is its first entry, `/rd`, the unit of a bootloader's status region that holds the RD certificate
  (novoboot's `rdcert.nv`): write-once, with 128 bytes of `0xFF` as the revocation, read back after the write, and never in the volume.
  `smprd.board_rd` is the board's unit.  `tests/rd_tests.nv` has 15 cases.
- The host client is the package smp-client-nv, which depends on this one.  `smpclient`, `smpcli`, the `mcumgr-nv` command (`src/main.nv`) and
  the `main` key of the manifest are gone from this package: it is a library with the `host_server` example and the device programs, and has no
  command.  `smpclient`'s `Wire` trait is smp-client-nv's `smptransport.Wire`, beside a `Transport` trait that carries a packet at a time.
  The commands of the old program are the commands of `smp-client-nv` under the same names (`echo`, `params`, `reset`, `image ...`, `fs ...`,
  `pack`, `unpack`), with `--serial` added to `--tcp` and `--dev`.
- `smpreq` and `smppack` stay: the suites of this package build their requests with the first, and the packages the server accepts with the second.
- The device programs are unchanged.  A device program links the modules it names, and none of them reached the client, so the sizes of
  `examples/nrf52832_device.nv` and `examples/stm32f407_device.nv` are what 0.1.3 built to.
- `examples/nrf52840_device.nv`: the nRF52840-DK over its serial port (`--hci-uart=physical`, the probe's virtual COM port, 115200 baud), with the
  image store, the file group over a novofs volume and the data region as image 1.  Its serve loop is not `@no_alloc`: a data image mounts the
  volume again, which allocates it in the arena.
- The suites pass under the minimum and the maximum config of `novo config ci`, which a publish runs.  `tests/rd_tests.nv` reads the certificate back
  in pieces of `chunk_bytes`, as a client does, where it took the 128 bytes in one response; `tests/nvfs_tests.nv` expects a file of
  `max_file_bytes` to meet the 32 KiB volume of the suites as ENOMEM when the key is above 16 KiB, and a read longer than the buffer to be cut
  at `smp_buf_bytes`.  The server is unchanged.
- `tests/data_tests.nv` has 15 tests (the one that drove the client with a data image is `tests/volume_tests.nv` of smp-client-nv, and one test more feeds the framing and the file group to a session with a data region), `tests/edge_tests.nv` has 11 and
  `tests/client_tests.nv` is smp-client-nv's.

## 0.1.3 — 2026-11-15

- The file group over a novofs volume.  `smpnvfs` is a `FileStore` for a mounted volume
  (`NvfsFiles`, and `size`, `read` and `write` for a program that remounts its volume): a
  download reads the file in pieces of at most 512 bytes, and an upload is gathered in
  `max_file_bytes` of RAM and written with one `file_write` at its last chunk, so a cut upload
  leaves the volume as it was and a file larger than the buffer is answered 7 (message size) at its
  first chunk.  `smpfs` answers the hash command (the CRC-32 of the file or a range, as `output`; `sha256`
  is 8, any other type 3) and the supported-types command (`crc32`, a number of 4 bytes).
  The Go `mcumgr` and `smpmgr` both send and read the `data` of a file as a byte string.
- The data region as image 1 of the image group (`smpdata`, `DataStore`).  An upload that
  carries `image` 1 is the file `novofs-tools mk --target` wrote: the server checks the length
  and the superblock record in the first 128 bytes against the device's geometry before any erase,
  asks the program to let the volume go (10, busy, if it cannot), erases the region, programs the file as it
  arrives and the first page of block 0 last, which seals the block, so that a cut upload is
  formatted by the next `mount_with(dev, cfg, true)`.  The slot information lists image 1; a state
  write that names it is answered 8.  `handle_with`, `answer_with` and `feed_with` take the data store; the
  entries without `_with` are for a device with no data region, and a build for it holds none of `smpdata`.
- `smpflash`: a data region of 64 blocks of 512 bytes in RAM with power-cut injection, a novofs `Flash` device
  and its `DataStore`, for the suites and the host server.  The host server serves a novofs volume on it
  (`--volume FILE`), and `fs status`, `fs hash`, `fs close` and `image upload --image N` are commands of the
  client and the `mcumgr-nv` program.
- Dependencies: novofs ^0.3.2 and crc-nv ^0.1.6 (the superblock's CRC-32C, with the functions that allocate nothing).
- `tests/nvfs_tests.nv` (6 tests) and `tests/data_tests.nv` (15) are new, `tests/fs_tests.nv` has 3 more, and the
  data upload runs under QEMU in `tests/embedded_probe.nv`.  The suites cut the upload of a data image at each of its
  76 flash operations and read what the next mount finds.

## 0.1.2 — 2026-11-14

- `smpout` and `smpsess.answer`: a transport that sends a response in pieces can have the next
  request arrive before the last response has gone, and a client that keeps several upload requests
  in flight (the window of nRF Connect Device Manager's uploader) got no answer to the ones that
  came early.  The session now holds a queue of responses (`Smp.out`, `smp_buf_bytes` bytes of
  RAM more than before), `answer` executes the request and queues its response, and the transport
  takes the oldest first.  A request that is not an upload and comes while a response waits is
  refused with EBUSY, and an upload request that finds the queue without room is answered with the
  offset the server expects, which is what a request at the wrong offset is answered with; either
  is a response of its own.  `tests/queue_tests.nv` has 8 tests.
- `smpsim.restart` erases the three state words of the image that leaves slot A in a swap, unless
  its trial failed, as novoboot's bootloader does (`orbit/novoboot`, `swaprec.nv`): an image that
  a request had marked pending and confirmed was swapped back in at the next plain reset after the
  update that replaced it was confirmed.  `tests/image_tests.nv` has the cases (three tests: the marks of a swap, the marks of a failed trial, and which request marks an image confirmed).

- The image list leaves out a slot 1 that holds the first part of an image.  `smpboot.info_of` took a slot for an image when its header passed the
  checks, and the header is the first page an upload writes, so an upload that stopped half way (a phone that went out of range) listed an image with
  the hash of the whole file.  nRF Connect Device Manager reads the list before an upload, took the upload as done and sent `confirm`, which the
  device answered with ECORRUPT; the app printed "No free slot (9)" and never uploaded again.  The list now asks `bootslot.whole` of novoboot
  (the image is marked, or the last page of the image holds a byte other than 0xFF), so a client finds no image and uploads, and the answer to the first
  request is the offset the transfer goes on from; `test` and `confirm` that name the hash answer ENOENT and `erase` works.  A power cut inside
  the last page leaves a page written in part that counts as written; the hash check of `test` and `confirm` refuses it.  `tests/image_tests.nv`
  has 3 tests more, and the power-cut loop lists slot 1 only for a whole image.
- The dependency on novoboot is the range `^0.2.1` of the registry, in place of the path to the monorepo.
- The suites follow `smp_buf_bytes`, `chunk_bytes` and `max_file_bytes`: the case of a full buffer, the queue that does not take a second response, the packet
  that does not fit, the pieces of a download, the file larger than the store and the figures of `smpbudget` are computed from the keys and not written for the
  defaults, so that `novo config ci` passes at the largest values of the schema.  The schema's `min_build` of `smp_buf_bytes` (512) and of `max_file_bytes`
  (1024) say where the tested range begins: the suites send images and a file of 700 bytes, which a buffer of 128 or a store of 64 cannot hold.

## 0.1.1 — 2026-11-14

- `smpfrag`: the receiver of a packet carried in pieces with no end mark, as the
  SMP service of Bluetooth Low Energy carries it.  `rx_byte` puts the bytes of
  the pieces together in the session's request buffer by the Data Length of the
  first piece and answers the packet's length when it is whole, or a negative
  number for eight bytes that are no header and for a packet larger than the
  buffer; `room` and `next_piece` cut a response by the ATT_MTU.  It builds on
  the embedded tier and allocates nothing; `tests/frag_tests.nv` has 7 tests.

## 0.1.0 — 2026-11-14

The first release. It provides the server half of SMP, the Simple
Management Protocol of MCUmgr, for a device with no heap allocator, and a
host client.

- `smphdr`, `smpcbor`, `smprsp`: the 8-byte header in versions 0 and 1, the
  error codes, flat CBOR maps read and written over cbor-nv's `cborhead`, and
  the `rc` and `err` forms of an error response.
- `smpimg`, `smpos`, `smpfs`: the image group (state read and write, upload
  with resume by offset, erase, slot information), the OS group (echo,
  reset, parameters, bootloader information; task and memory pool statistics
  answer ENOTSUP) and the file group (download, upload, status, close), each
  as a trait a device implements and the code that answers a request with a
  response.
- `smpserial`: the console framing, with the CRC-16 of polynomial 0x1021 and
  initial value 0 written in the package, because crc-nv has the initial
  value 0xFFFF only.
- `smpboot`: the image store over novoboot's slot writer. It reads both slots'
  NOVB headers as MCUboot's flags, and accepts a bare NOVB image or the
  package of `smppack` around one.
- `smpram`, `smpsim`: a file store that keeps one file in RAM, and the
  bootloader's start-up on RAM slots, for a host server.
- `smpreq`, `smpclient`, `smpcli`, `smppack` and the `mcumgr-nv` command: the
  host client over a TCP socket or a serial device, and `pack` and `unpack`.
- `examples/host_server.nv`, which serves the protocol on a TCP port for
  the `mcumgr` client of Apache Mynewt, and the device programs
  `examples/nrf52832_device.nv` and `examples/stm32f407_device.nv`.
- Configuration keys `smp_buf_bytes`, `chunk_bytes` and `max_file_bytes`;
  `smpbudget` adds up the RAM they cost.

Measured on the `mcumgr` client of Apache Mynewt (module version
`v0.0.0-20221004073047-5c56bd24066c`) against `examples/host_server.nv` over a
pty: `echo`, `image list`, `image upload -e`, `image test`, `reset`,
`image confirm`, `image erase`, `fs upload` and `fs download` complete.
Line coverage of `src/` is 100 %.
