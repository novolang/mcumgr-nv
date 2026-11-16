# mcumgr-nv

SMP, the Simple Management Protocol of MCUmgr, is the protocol that
`mcumgr`, nRF Connect Device Manager and `smpmgr` speak to a device that runs
MCUboot, Zephyr, the nRF Connect SDK or Apache Mynewt.  It lists the images a
device holds, uploads a new one, marks it for a test and confirms it.  This
package is the server half of SMP for a device that has no heap allocator,
over the console framing of a serial line, with the image group written on
the slot writer of [novoboot](https://novo-lang.org/packages/novoboot) and the
file group over a mounted [novofs](https://novo-lang.org/packages/novofs)
volume.  The client that talks to such a device from a host is the package
[smp-client-nv](https://novo-lang.org/packages/smp-client-nv), which depends on this one.

## What it is

A packet is an 8-byte header and a CBOR body.  A request is answered by a
response with the same group, sequence number and command, and a body that is
a map, empty on success.  The groups this package serves are the OS group (0),
the image group (1) and the file group (8).  The body is a flat map of text
keys, so the server reads it with cbor-nv's head codec, `cborhead`, and builds
no value tree.

The serial transport sends a packet as lines of text.  The first line starts
with the bytes 0x06 0x09 and each later line with 0x04 0x14.  The rest of a
line is base64, and a line ends with a newline.  The first line begins with
the length of the packet plus 2, and the last ends with a CRC-16 of the
packet.

The device is a pair of slots.  The image that runs is in the first and an
update is written into the second.  `image upload` writes the second slot,
`image test` marks it for the next start, and the bootloader swaps the slots
and starts the update on trial.  `image confirm` makes it permanent; an update
that is reset before it is confirmed is replaced by the image it came from.

## Install

```
novo pkg add mcumgr-nv
```

## Example

A device program that serves SMP on the board's console and writes the second
slot of the board's `[flash]` table:

```novo ignore
use bootdev
use smpserial
use smpstate
use smpsess
use smpos
use smpfs
use smpboot

var sess = smpstate.session()

@value
struct Console
    id: Int

impl SmpPort[hw] for Console
    fn take_byte(self) -> Int [hw]
        hal.uart.try_read_byte()

    fn put_byte(self, b: Int) [hw]
        hal.uart.write_byte(b)

@value
struct BoardOs
    id: Int

impl OsInfo[hw] for BoardOs
    fn reset(self) [hw]
        hw.dsb()
        hw.mmio_write(0xE000ED0C, 32, 0x05FA0004)

    fn bootloader(self) -> Str [hw]
        "novoboot"

fn main() [hw, mutate]
    bsp.board.init()
    smpboot.set_policy(bsp.board.flash_header_bytes(), bsp.board.flash_chip_id(),
                       bsp.board.flash_board_id(), bsp.board.flash_signing_required())
    let slots = bootdev.slots(bsp.board.flash_slot_a_start(), bsp.board.flash_slot_a_bytes(),
                              bsp.board.flash_slot_b_start(), bsp.board.flash_slot_b_bytes())
    let img = BoardStore { dev: slots }
    let port = Console { id: 0 }
    while true
        hal.watchdog.feed()
        let b = port.take_byte()
        if b >= 0
            let _ = smpsess.feed(img, BoardOs { id: 0 }, NoFiles { id: 0 }, port, var sess, b)
```

`examples/nrf52832_device.nv` and `examples/stm32f407_device.nv` are this
program for the two boards.  `examples/nrf52840_device.nv` is the program for
the nRF52840-DK over the board's serial port (built with `--hci-uart=physical`,
the virtual COM port of the debug probe), with the file group over a novofs
volume in the data region and the region as image 1; `novo update --serial`
reaches it.  `examples/nrf52840_external/` is the same program with the
data region on the MX25R6435F beside the chip: a project of its own whose
`[flash]` table puts `data` on the part (the table form is on [the
manifest page](https://novo-lang.org/docs/manifest#flash-external)), and
whose `src/main.nv` is a copy of `nrf52840_device.nv` with two comments changed; nothing in the program
names the part, because `nvfs.region_flash()` answers the device the table
names.  Built from its folder, the program is 4,520 bytes of flash and 256
bytes of RAM larger than the internal one.  `examples/nrf52840_staged/` is the
same program for the staged layout: a project whose `[flash]` table gives
slot A every page of the chip's flash above the bootloader and stages the
update, and the backup of slot A, on the MX25R6435F (the table is on [the
manifest page](https://novo-lang.org/docs/manifest#flash-staged)).  What the
program calls slot B is the staged range: the toolchain gives
`bsp.board.flash_slot_b_start()` the address the chip maps the part at, so the
slot writer, `list` and `image test` work on it as they do on a slot in the
chip, and the program's one addition is a call of `hal.boot.unit_bytes` on that
address in `main`, which starts the part before the core reads it.  The
bootloader for it is `staged/staged.nv` of novoboot.  `examples/nrf52840_usb/`
is that program with the serial line on the chip's own USB port: the nRF USB
connector (J3) presents a CDC-ACM function through the `usbnrf` driver of
[usb-nv](https://novo-lang.org/packages/usb-nv), the host binds it as
`/dev/ttyACMn`, and `novo update --serial /dev/ttyACMn` talks to it with the
debug probe's serial port left free for flashing and logs.  Its port, `src/cdcport.nv`, is a
`SmpPort` of two functions over the device's loop; a CDC data endpoint's
packet is 64 bytes, the line framing puts the pieces of a longer write
together, and the port has no limit of the kind the probe's has.  Delete the
`[flash]` block of its manifest for the board's own A/B table.  The same session on a
host, over slots in RAM and a TCP port, is `examples/host_server.nv`.

A request and its response, as the bytes of the packet before the framing:

| Request | Bytes |
| --- | --- |
| echo "hello", sequence 1 | `02 00 00 09 00 00 01 00` `a1 61 64 65 68 65 6c 6c 6f` |
| the response | `03 00 00 09 00 00 01 00` `a1 61 72 65 68 65 6c 6c 6f` |

The header is the operation (2 write, 3 write response), the flags, the body
length, the group, the sequence number and the command.  The body is the map
`{"d": "hello"}` and `{"r": "hello"}`.

## What the package contains

| Module | Contents |
| --- | --- |
| `smphdr` | The 8-byte header in versions 0 and 1, the operations, the groups and the error codes. |
| `smpcbor` | A key looked up in a flat CBOR map, and heads, strings and pairs written, over `cborhead`. |
| `smprsp` | The frame of a response, and an error in the `rc` form or the `err` form. |
| `smpserial` | The console framing: the receiver, the sender, the CRC-16. |
| `smpstate` | The session: two packet buffers, the queue of responses that wait, the receiver and the progress of an upload. |
| `smpimg` | The image group and the `ImageStore` trait it asks of a device. |
| `smpos` | The OS group and the `OsInfo` trait. |
| `smpfs` | The file group (download, upload, status, CRC-32, supported types, close), the `FileStore` trait and `NoFiles`; the `DeviceFiles` trait, the table of device files, and `Devices`, which puts a table before a `FileStore`. |
| `smprd` | The RD certificate as the device file `/rd`: `RdFile`, a `DeviceFiles` entry over an `RdUnit` (`BoardRd` is the board's unit), write-once, with the erased pattern as the revocation. |
| `smpnvfs` | `NvfsFiles`, a `FileStore` over a mounted novofs volume, and `size`, `read` and `write`, the three calls a program's own store makes. |
| `smpdata` | The data region as image 1: the `DataStore` trait, the check of the first block, and the upload. |
| `smpsess` | `handle`, which answers one request, `answer`, which queues the response behind the ones that wait, and `feed`, which takes one byte of a line; `handle_with`, `answer_with` and `feed_with` for a device with a data region. |
| `smpout` | The queue of responses that wait to be sent, oldest first. |
| `smpboot` | `ImageStore` over novoboot's slot writer, for a board and for slots in RAM. |
| `smpram` | A `FileStore` that keeps one file in RAM. |
| `smpflash` | A data region in RAM with power-cut injection: a novofs `Flash` device and the `DataStore` over it, for the suites and the host server. |
| `smpbudget` | The RAM the configuration keys add up to. |
| `smpsim` | The bootloader's start-up on slots in RAM, for a host server. |
| `smpreq` | Requests to a server and readings of its responses. The suites of this package send their requests with it, and the client of smp-client-nv builds on it. |
| `smppack` | The package around a NOVB image, and the image taken out again. The suites build the packages the server accepts with it, and the client writes them with it. |

## How to choose an entry point

A serial device calls `smpsess.feed` with each byte it reads.  A transport
that already delivers whole packets, such as a Bluetooth service, writes the
packet into `sess.rx` and calls `smpsess.handle`, which leaves the response in
`sess.tx`.  A host talks to a device with the commands of smp-client-nv
(`smp-client-nv`, and `novo update` of the toolchain), or with `mcumgr`,
nRF Connect Device Manager or `smpmgr`.

## Device files

A device serves some files from flash regions it owns, not from its volume: the RD certificate of a production device, which the bootloader
reads at every start, is one.  The file group looks a name up in a table of device files before the volume.  `smpfs.DeviceFiles` is the
table, a trait with four methods (`dev_entry` gives a name an entry number, `dev_len`, `dev_read` and `dev_write` serve the entry), and an
entry keeps its own mode: read-only answers `ENOTSUP` to a write, write-once answers `EACCESSDENIED` to a second one.
`smpfs.Devices { dev: table, files: store }` is the `FileStore` that asks the table first and the store otherwise, so the volume's files keep
their paths and a name the table does not know is the volume's.

`smprd.RdFile` is the first entry, `/rd`, the unit of the status region that holds the certificate (`docs/embedded/bootloader.md` of the
novo-lang repository, Signing).  `status` gives 128 bytes while the unit holds a certificate and `ENOENT` while it is erased; `file` and `hash`
read it back.  An upload is gathered in RAM, 128 bytes, and written when the last piece has arrived, then read back: a unit that holds a
certificate answers `EACCESSDENIED`, bytes that are not a certificate (the magic `NRDC` and version 1) `EINVAL`, and 128 bytes that are all
`0xFF` erase the unit, which revokes the certificate.  The server does not check the signature; the bootloader does, at its next start.

```novo ignore
let rd = smprd.RdFile { unit: smprd.board_rd(bsp.board.flash_rd_start(), bsp.board.flash_rd_bytes()) }
let files = smpfs.Devices { dev: rd, files: smpnvfs.NvfsFiles { vol: vol } }
// ... smpsess.handle(store, os, files, var sess, n)
```

## The rules a user needs

1. **A response repeats the version of its request.**  Version 0 reports an
   error as a top-level `rc`.  Version 1 reports an error of a group as
   `err`, a map of the `group` and the `rc`.  An error of SMP itself, such as
   a group the server does not have, is a top-level `rc` in both.  Zephyr SMP
   protocol, "Error handling".
2. **The error codes are those of `mcumgr_err_t`.**  1 unknown, 2 no memory, 3
   invalid, 5 not found, 6 bad state, 7 message size, 8 not supported, 9
   corrupt, 10 busy, 11 access denied.
3. **A request body is a definite map of text keys.**  A value is an integer,
   a boolean, a byte string or a text string.  A nested map, a tag or an
   indefinite length is answered 3 (invalid).
4. **The task statistics, memory pool statistics, date and time, console echo
   control, OS information and core commands are answered 8 (not
   supported).**
5. **`image list` lists the images whose header holds and whose bytes are
   all there.**  Slot 0 is the first
   slot: `active`, `bootable`, and `confirmed` when its confirmed word is set
   or it was never on trial.  Slot 1 is the second: `pending` when it is
   marked and not yet tried, `permanent` when it is marked pending and
   confirmed together.  An image whose trial failed is not listed, and
   neither is an image of which an upload has written the first part: a client
   that reads the list before it uploads finds no image, sends the file, and
   the answer to its first request is the offset the upload goes on from.  The
   `version` is "major.minor.patch" and the `hash` is the SHA-256 in the
   image's header.
6. **`image upload` checks the header before it erases anything.**  The
   magic, the header's CRC-32C, the chip and board, the size against the slot
   and the unsigned bit against the manifest's `signing` key.  It answers 3
   for a header that is not the device's, 2 for an image larger than the
   slot, 11 for an unsigned image where signing is required and 6 when the
   second slot holds the image the device could go back to.
7. **The second slot is erased whole, through the end of the image, when the
   header is complete.**  On a board with 128 KB sectors that takes about a
   second, and the response to the request that completes the header is late
   by that long.  A client's timeout must exceed it.
8. **The server answers every upload request with the offset it expects
   next.**  A request at another offset changes nothing and is answered with
   that offset.  A first request whose header equals the header staged in the
   second slot does not erase it: the answer is the offset of the first page
   that was not written, so an upload cut by a reset continues.
9. **The file may be the image or a package around it.**  A package is a
   32-byte MCUboot header, the image and a trailer that holds the image's
   SHA-256 (`smppack`).  The server stages the image and ignores the trailer.
   The `smp-client-nv pack` command and `novo image pack` of the toolchain
   write a package; both write the same bytes.
10. **`image test <hash>` programs the pending word of the second slot.**  The
    next reset swaps the slots and starts the update on trial.  A second test
    of the same image writes nothing, and a test of an image whose trial
    failed is answered 6.  `image confirm` without a hash programs the
    confirmed word of the first slot.  `image confirm <hash>` of the staged
    image programs its pending and confirmed words, so that the bootloader
    starts it and never reverts it.
11. **`image erase` erases the second slot** unless it is marked for the next
    start or holds the image the device could go back to (6).
12. **`reset` answers first and then resets**, after the response is on the
    wire.
13. **A packet is at most `smp_buf_bytes` long.**  The answer to the
    parameters request names it.  A line of the serial framing carries at
    most 93 bytes of a packet.
14. **A file is named by an absolute path and the data of a chunk is a byte
    string.**  The Go `mcumgr` and `smpmgr` send `data` of an upload as a byte
    string and read the `data` of a download as one, although Zephyr's page
    types the upload's as a text string.  A path is printable ASCII.
15. **A file is gathered whole before it is written.**  The volume has no write
    at an offset, so the server holds the upload in `max_file_bytes` of RAM and
    calls `file_write` once, when the last chunk has arrived.  A file larger than
    the buffer is answered 7 (message size) at its first chunk and nothing is
    held or written; a file that is cut short is not a file, and the volume keeps
    the one that was there.
16. **`fs hash` answers the CRC-32 of the file or of a range.**  The polynomial
    is 0xEDB88320 reflected with the start and the final xor 0xFFFFFFFF, which
    Zephyr's `crc32`; the number comes back as `output`, with `type`, `len`
    and, when it is not 0, `off`.  `sha256` is answered 8 and any other type 3.
    The supported types are `crc32` alone, a number of 4 bytes.
17. **Image 1 is the data region.**  An upload with `image` 1 carries the volume
    image `novofs-tools mk --target` wrote, whose length must be the region's
    (3 otherwise, with nothing touched).  The server holds the first 128 bytes and
    checks the superblock record in them against the device's block size, block
    count and record start before it erases anything (3 if it fails), asks the
    program to let the volume go (10 if it cannot), erases the region and
    programs the file as it arrives, last the first page of block 0, which holds
    the word that seals the block.  A cut upload leaves block 0 unsealed and
    `mount_with(dev, cfg, true)` formats the region.  The image group lists
    image 0 only; the slot information lists image 1 with the size of the region;
    a state write that names image 1 is answered 8.  The check is that of the
    toolchain's `novo flash --data` for an image whose superblock is in block 0,
    which every image `novofs-tools mk` writes has; an image with its superblock
    in block 1 alone is refused.

## Running on a microcontroller

The modules `smphdr`, `smpcbor`, `smprsp`, `smpserial`, `smpfrag`, `smpstate`,
`smpout`, `smpimg`, `smpdata`, `smpos`, `smpfs`, `smpsess`, `smpboot`, `smpram` and
`smpbudget` build for a microcontroller with no heap allocation after start-up, on
the embedded tier.  `smpnvfs` builds for it too, and allocates: a path is a string,
which a device builds in the arena, inside a `system` block, from one-character
literals (the embedded tier has no other way to make a string from a byte), so a
program that serves files over a volume has an arena.  `smpfrag` is for a transport that carries a packet in pieces and
marks no end, such as Bluetooth Low Energy: `rx_byte` puts the pieces together
in the session's request buffer by the Data Length of the first, `room` and
`next_piece` cut a response by the link's ATT_MTU.  Such a link can have the next
request arrive before the last response has gone, and a client may keep several
upload requests in flight: `smpsess.answer` answers each, queues its response in
`smpout`, and the transport sends the oldest first.  A request that is not an upload
and comes while a response waits is refused with EBUSY; an upload request that finds
the queue without room is answered with the offset the server expects, which makes
the client send the chunk again.  The GATT service itself is
in the package noble-services (`smp_gatt`), which asks a server like the one in
orbit/noble-examples/pc/fota_product.nv for the bytes.
`tests/embedded_probe.nv` builds them for a Cortex-M4 and, under QEMU, frames
an echo request and a parameters request, feeds them to a session and decodes
the responses, then sends a data image of two blocks as image 1 and compares the
blocks it programmed.  The device programs in `examples/` build for the nRF52832-DK
and the STM32F407G-DISC1 with the serve loop checked for allocation.

`smpreq`, `smppack` and `smpsim` use byte buffers and strings and are for a host.  The package declares the `host`
layer for that reason, so the registry publishes the embedded tier for the
modules above and not for the package as a whole.  A device program names the
modules it uses.

A session is one module-level variable, taken by address by every function.  Its
size comes from three configuration keys, written in a config file under a
`[mcumgr-nv]` section:

| Key | Default | Meaning |
| --- | --- | --- |
| `smp_buf_bytes` | 512 | The buffer a request is reassembled in, the buffer a response is written to and the queue of responses that wait each. |
| `chunk_bytes` | 256 | The most file octets one download response carries. |
| `max_file_bytes` | 1024 | The largest file the RAM file store holds, and the RAM that gathers an upload for a novofs volume. |

`novo config explain` prints the storage they cost: with the defaults 2,176
bytes for the session's buffers and 1,024 for the RAM file store.

The size of the two device programs and of two programs to compare them with,
from the memory report of the build, is in the table.  The first comparison
does nothing but start the board and feed the watchdog.  The second calls
every method of the image store and no code of the protocol.

| Board | Device program | Does nothing | Calls the image store |
| --- | --- | --- | --- |
| nRF52832-DK | 42,276 B flash, 6,132 B RAM | 4,380 B flash, 2,320 B RAM | 23,736 B flash, 4,804 B RAM |
| STM32F407G-DISC1 | 42,944 B flash, 6,164 B RAM | 5,488 B flash, 2,624 B RAM | 24,516 B flash, 4,836 B RAM |

The protocol over the image store is 18.1 KB of flash and 1,328 bytes of RAM on
the first board and 18.0 KB and 1,328 bytes on the second (measured with novo
0.25.0-71, 2026-11-15; the figures of 0.1.2 were measured with an earlier build of
the compiler).  These programs serve no files and no data region (`NoFiles`,
`NoData`), and a build for them holds none of `smpdata`: the checksum and the
supported types of the file group are what 0.1.3 adds to them, 0.9 KB of flash
on the first board and 0.7 KB on the second.

A device that serves files over a novofs volume and takes the data region as an
image adds the filesystem, which is 45.7 KB of flash by novofs's own report, its
buffers and the 1,032 bytes that gather an upload; the program that does it on
the nRF54LM20 DK, the firmware update demo of orbit/noble-examples, measures
49.1 KB of flash and 3.2 KB of RAM more than the same program with `NoFiles`.

## What is not MCUmgr

- The wire is SMP's, and the file the slots hold is not MCUboot's.  The images
  are NOVB images; an MCUboot header is only the wrapper of a package.
- MCUboot's swap types (none, test, permanent, revert, fail, panic) over swap
  using scratch, offset, move, overwrite-only, direct-XIP and RAM load have no
  counterpart.  novoboot has one exchange through a swap area and keeps its
  state in the header's three words.  The answer to the bootloader information
  query `mode` is 1, swap using scratch, which is the nearest value.
- The `upgrade` flag of an upload is honoured by comparing the version of the
  header with the running image's.  The answer to bootloader information has no
  `no-downgrade`, because novoboot compares no versions.
- The image group holds two images: number 0, the firmware, and number 1, the data
  region, which has no hash, no version and no revert.  The slot of an erase must be 1.
- The groups for statistics, settings, log, crash, split, run, shell and
  enumeration answer 8.
- A file of the file group is held whole in RAM until its last chunk has arrived;
  `smpram` holds one file, and `smpnvfs` writes it to a novofs volume.
- In a request of version 1 an error of the file or the image group is the map `err` with
  the group and the code of `mcumgr_err_t`, and Zephyr's group codes are not translated: the
  code 7 that `smpmgr` shows as `FILE_READ_FAILED` is "message size" here.  A request of version
  0, which the Go `mcumgr` sends, gets a top-level `rc`.
- Bluetooth and UDP transports are not here.  A transport that delivers whole
  packets calls `smpsess.handle`.

## Related packages

- [novoboot](https://novo-lang.org/packages/novoboot) is the bootloader and the
  slot writer this package writes through.
- [cbor-nv](https://novo-lang.org/packages/cbor-nv) is the CBOR codec; its
  `cborhead` is the part a device can use.
- [dfu-nv](https://novo-lang.org/packages/dfu-nv) updates a device over Nordic's
  serial protocol and USB DFU 1.1, on the same slot writer.
- [smp-client-nv](https://novo-lang.org/packages/smp-client-nv) is the client of
  this server for a host: the `smp-client-nv` command and the `novo-update` command that
  `novo update` runs.  The two packages used to be one; the client moved out in 0.2.0.

## Development

The package depends on novoboot 0.2.1 or a later 0.2 release, from the registry.
Build the host server, and run the suites and the coverage:

```bash
novo build examples/host_server.nv -o host_server
bash tests/coverage.sh
```

To run the reference client against the host server, make a pty of its port
and name it:

```bash
host_server --slot-a a.img --volume region.bin --port 4000 &
socat -d -d pty,raw,echo=0,link=/tmp/smp-pty TCP:127.0.0.1:4000 &
mcumgr --conntype serial --connstring dev=/tmp/smp-pty,baud=115200,mtu=512 image list
mcumgr --conntype serial --connstring dev=/tmp/smp-pty,baud=115200,mtu=512 fs upload f.bin /f.bin
mcumgr --conntype serial --connstring dev=/tmp/smp-pty,baud=115200,mtu=512 image upload -n 1 files.bin
novofs-tools cat region.bin /f.bin
```

The server's files are a novofs volume on a data region of 64 blocks of 512 bytes
in RAM (the geometry of the nRF54LM20 DK's), which `--volume` loads from and
writes to a file after every request, so that `novofs-tools` reads what a client sent.
`files.bin` is `novofs-tools mk files -o files.bin --target=nrf54lm20-dk`.  `smpmgr`
speaks the same: `smpmgr --port /tmp/smp-pty file upload f.bin /f.bin`, `file download`,
`file get-hash`, `file read-size`, `file get-supported-hash-types`, and `image upload
--slot 1 --format any files.bin` for the data region.

`mcumgr` is installed with `go install
github.com/apache/mynewt-mcumgr-cli/mcumgr@latest`.  The facts below are what
the client of Apache Mynewt does, read from its source and from the server's
log.

- `image upload` sends no request before its first chunk, and the first chunk
  of a 512-byte serial MTU carries 297 bytes of the file.  The option `-e` is
  its default.
- It sends chunks one at a time over a serial line and continues from the
  `off` of each response; a chunk it sent again after a response that did not
  arrive is answered with the offset the server expects.
- It never stops retrying a link that has closed, so a script gives it a time
  limit.
- It sends `hash` as null when `image confirm` has no argument.
- `fs upload` sends `data` as a byte string, and `fs download` reads it as one; the Go
  client has no hash or status command, and `image upload -n 1` sends the first chunk with
  `image` 1.

## Sources

- Zephyr SMP protocol: <https://docs.zephyrproject.org/latest/services/device_mgmt/smp_protocol.html>
- Zephyr SMP groups 0, 1 and 8:
  <https://docs.zephyrproject.org/latest/services/device_mgmt/smp_groups/smp_group_0.html>,
  <https://docs.zephyrproject.org/latest/services/device_mgmt/smp_groups/smp_group_1.html>,
  <https://docs.zephyrproject.org/latest/services/device_mgmt/smp_groups/smp_group_8.html>
- Zephyr SMP transport (serial framing):
  <https://docs.zephyrproject.org/latest/services/device_mgmt/smp_transport.html>
- `mcumgr_err_t` and the header size:
  <https://raw.githubusercontent.com/zephyrproject-rtos/zephyr/main/include/zephyr/mgmt/mcumgr/mgmt/mgmt_defines.h>
- MCUboot image format: <https://docs.mcuboot.com/design.html>
- RFC 8949, CBOR, section 3.
- The CRC-16 with polynomial 0x1021 and initial value 0 is the catalogue's
  CRC-16/XMODEM, with the check value 0x31C3 over "123456789".

## Tests

```bash
novo test tests/cbor_tests.nv      #  7: the header and the flat maps
novo test tests/serial_tests.nv    #  3: the CRC-16 and the framing
novo test tests/session_tests.nv   #  9: requests through the framing, the OS group, errors
novo test tests/fs_tests.nv        # 11: the file group, the checksum and the supported types
novo test tests/rd_tests.nv        # 15: the RD certificate as `/rd`: written in pieces, read back, write-once, revoked, refused, and the volume beside it
novo test tests/nvfs_tests.nv      #  6: the file group over a novofs volume
novo test tests/data_tests.nv      # 15: the data region as image 1, the vectors of the toolchain's check, a cut at each flash operation
novo test tests/image_tests.nv     # 18: the image group, resume, a power cut at every flash operation, the marks of a swap
novo test tests/queue_tests.nv     #  8: requests in flight, answered in order through the queue of responses
novo test tests/store_tests.nv     #  5: the image store called out of order and with a failing flash
novo test tests/edge_tests.nv      # 11: lines and requests a server must survive
```

`tests/coverage.sh` merges the suites and reports the line coverage of `src/`.

## Licence

Apache-2.0.
