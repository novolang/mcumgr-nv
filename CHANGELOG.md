# Changelog

All notable changes to mcumgr-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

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
