# The link to the phone (BLE), and talking to a phone app without notifications

Seen on a second watch (2026-12-03, [issue #3](https://github.com/yksen/fit3-toolkit/issues/3)): R390XXU0AZA3, an Android phone with Galaxy Wearable connected the whole time. Nothing here needs the
Bluetooth patches. The frame format was read in the source of Fit3-App (an open-source replacement of the phone plugin); the code was our own. Tags as in [details.md](details.md): [watch], [code].

## The link

- Galaxy Wearable talks to the watch over **BLE GATT**, one service `0x1A1A` (`00001a1a-0000-1000-8000-00805f9b34fb`). The watch sends by **notifications** on `797ae4e9-2e58-4fe8-b48d-b5c79599fb9b`
  and receives by **writes** on `63e30bad-4206-4596-839f-e47cbf7a4b5d`. The file service of [protocol.md](protocol.md) (RFCOMM channel 29) is a separate pipe. [watch]
- On top, Samsung's accessory protocol carries the watch's services by number: 7 notifications, 9 music, 11 settings, 15 cards, 30 files (update), and others. **Not encrypted.** [watch]
- A frame: a prefix, a body, the CRC16 of the body (ARC: reflected polynomial `0xA001`, initial 0; 2 bytes, high byte first). [watch]
  - prefix: `L L` (the body length twice) when the body has 255 bytes or less, else `Lhi Llo` and the CRC16 of those two bytes;
  - body: a flags byte (bits 7-6 not 0: a control frame; bits 2-1: the kind, 0 single, 1 first, 2 continuation, 3 last), a byte `stream << 5 | number`, then, in the kinds 0 and 1 only, the service
    number twice, then the message.
- BLE notifications may cut or group frames: resynchronise on a valid CRC. [watch] Galaxy Wearable negotiates an MTU of 517 and sends **one frame per write**. [code]

## Listening from a second phone app

Android shares the BLE link between apps: an app that connects to the watch and subscribes to the notify characteristic (the CCCD) receives what the watch sends to Galaxy Wearable, while Wearable stays
connected and keeps working. Read only, nothing written, MTU left alone. [watch] So presumably any phone app with the Bluetooth permission can read what the watch sends.

## Watch to phone, without a notification

`send_reply_frame` (`0x2c112f58`, see [details.md](details.md#8-notifications-and-quick-replies)) **does not check that the `seq_id` belongs to a notice**. An `.f3x` that calls it with a reserved number
(we use `0xFFFFFFFE` and `0xFFFFFFFD`, one per phone app) sends its text to the phone without any notification: the service 7 message `8a 02 01 <seq_id u32 little endian> 0a <len> <text>`. Galaxy
Wearable did nothing visible with it; the listening app picks it up. Two of our apps now send only this way. [watch]

## Phone to watch: a workaround, not an API

There is no handler of ours on the watch, so the phone app writes one frame that the firmware **ignores but keeps in RAM for a while**, and the `.f3x` looks for it there. [watch, code]

- The write handler of the characteristic `63e30bad-...` is `0x2c234a58`; it copies each write into a message (`0x2c24f584`) for the protocol. Since Wearable sends one frame per write, a write from
  another app is a whole frame of its own and cannot land inside one of Wearable's frames. [code]
- The phone writes a single frame (kind 0, number 0) on **service 25**, which no handler takes, with a text that starts with a marker (`F3M:<counter 00..99>:<code>`). Nothing visible happens on the watch. [watch]
- Its bytes stay in the Bluetooth stack's message heap (`0x2011e2f4`-`0x2011ee00`, declared at `0x2c235afc`) for about 5 s, and as a copy in the main heap for 1 s to over a minute (often about 30 s).
  There is no fixed address: after a sleep the message lands in another block. [watch]
- So the `.f3x` scans both zones every 100 ms (the 2.8 kB of the Bluetooth heap and the 64 kB of heap around the app) for the marker, keeps only counters ahead of the last one seen, and never writes the
  marker as a whole in its own code (it would find itself). Over a series of sends, **no miss**, and the scan keeps running with the screen off. [watch]
- A real handler (a service the firmware hands to an app) would be much better; we did not find one.

## Precautions we kept

- Never answer the handshake (control frame `0x14`); never write anything on services 30 (update) and 11 (settings: reset, restart).
- Write only single frames of 255 bytes or less, on a service with no handler, at most a few per second.
