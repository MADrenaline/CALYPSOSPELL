# One byte, one old handset, and the Super Mario theme

The phone plays the Super Mario theme because a stream of SIM data becomes code the processor executes. A missing bounds check lets that stream run past a small buffer. Bytes earlier in the stream place a demonstration program, the payload, in RAM, and place its address in the ATR. The decisive later change is one byte of a saved return address. That sends execution through existing firmware instructions, which load the payload's address and jump to it. A preceding character also rewrites one byte of an earlier interrupt frame so the wait loop can continue; that rewrite does not survive the next interrupt.

We demonstrated this in two stages. First, a test image with added branches showed that the stream could redirect execution. Then a clean OsmocomBB image used its own existing instructions to reach the payload delivered by the stream. The melody and repeating serial messages came from this second run.

## The handset on the bench

The handset is a Motorola C121, built around TI's Calypso chipset and an ARM7TDMI processor. It runs OsmocomBB, an open source GSM baseband firmware used for research on this generation of phones.

Unless labeled as the first test, the stack layout and instruction addresses below belong to the specific clean build used for the melody run. The first demonstration used a separate test image. “Clean” means an unmodified OsmocomBB build; the phone was already running research firmware in place of its original Motorola software. The addresses are build-specific: they depend on the exact OsmocomBB revision, compiler, and flags, and they are not claimed to transfer to any other build.

The setup requires the phone, a host computer, and SIMtrace2 acting as a SIM card. The data travels through the physical SIM connection, with no network or radio delivery involved.

## How a phone meets a SIM

When the phone powers a SIM and releases reset, the card sends its Answer To Reset, or ATR. This short greeting describes the card's communication parameters. Normal command-and-response exchanges, called APDUs, come afterward.

The attack happens during this initial receive, before any APDU exchange. The firmware's main initialisation routine places a 20-byte array on its stack and passes that array to the SIM driver. The stack is the RAM used for this local data and for saved execution state. The driver then sets up the receive like this:

```c
rx_buffer = data;                  /* destination for the next byte */
sim_rx_character_count = 0;
rxDoneFlag = 0;
sim_rx_max_character_count = len;  /* zero for the ATR */
```

Here, `rx_buffer` is a pointer: it holds the memory address where the next character will be stored. Each character carries one byte of stream data. Its arrival triggers a SIM interrupt, whose handler performs these operations:

```c
sim_rx_character_count++;
*rx_buffer = ch;                   /* write at the current address */
rx_buffer++;                      /* advance to the next address */

if (sim_rx_max_character_count &&
    sim_rx_character_count >= sim_rx_max_character_count)
        rxDoneFlag = 1;
```

Zero means there is no expected character count. But the length check runs only when that value is nonzero. The handler also never checks whether the destination has reached the end of the actual 20-byte array. Characters therefore keep being stored in consecutive memory locations beyond it.

A waiting-time interrupt ends the foreground wait when the line stays quiet long enough. That is not a buffer-capacity check, and ending the wait does not itself prevent further stores. For the demonstrated chain, the sender keeps characters arriving while the foreground code remains in its wait loop.

## What the card can write

The card controls the bytes and how many it sends. Their destination is determined by the receive pointer, which starts at the ATR buffer and advances one byte at a time. This gives a sequential overflow through a fixed stretch of memory.

A write-what-where would also give control over the destination. For example, if some copy path stores attacker-supplied data over an adjacent destination pointer, it can replace that pointer with a chosen address. A subsequent receive would then write through the corrupted pointer:

```text
Unchecked copy
        |
        v
Overwrite a destination pointer with a chosen address
        |                               "where"
        v
Later receive stores chosen bytes through that pointer
                                        "what"
```

That is the write-what-where pattern: controlling both the data and its destination. It is a comparison here, not a demonstrated stage of the melody run. The ATR run keeps the receive pointer advancing normally; it exploits the memory that the pointer eventually reaches.

Three different addresses appear in the successful chain. They have separate jobs:

| Address | What it controls | How it is used here |
|---|---|---|
| `rx_buffer` | Where the next received byte is written | Advances through consecutive memory locations |
| Saved interrupt return address | Where execution resumes after an interrupt | One byte is changed to enter existing firmware code |
| Address in ATR bytes 4–7 | Where the payload begins | Later loaded into `pc`, the program counter, to execute the payload |

The overflow changes the contents of memory at fixed addresses. It does not move the memory layout or turn the receive pointer into an arbitrary destination.

## Why the final overwrite is only one byte

The working stream contains 1,050 characters, far beyond the 20-byte array. “One byte” describes the decisive change to a saved address, not the size of the overflow. The bug is an unbounded receive, not an off-by-one. Its final step changes one stored byte of a pointer, a partial overwrite also used in some other exploits.

In this layout, character 1,050 lands on the second byte of the saved interrupt return address. The stream length is the distance needed to reach that byte; it is not the size of the payload.

The important memory locations in the melody build are:

```text
Higher addresses

0x0083fbec   Saved interrupt return address
0x0083fbe8   Saved CPU status
             Expected live-frame bytes: the saved registers and
             status the stream must reproduce (0x3f4 .. 0x417)
             Unused IRQ stack below the live frame (filler)

0x0083f7f4   Payload begins here
0x0083f7d8   ATR bytes 4..7: address of that payload
0x0083f7d4   Start of the 20-byte ATR buffer

Lower addresses
```

Each arriving character interrupts the foreground program. The interrupt entry code saves the CPU's working registers, status, and a return address that says where to resume; together with the handler's own live call frame, these saved values are the interrupt frame. The receive handler writes the incoming byte, then restores the saved state and resumes the program.

```text
One character arrives
        |
        v
Save a fresh interrupt frame
        |
        v
Store this character at the current receive pointer
        |
        v
Restore the frame and resume the interrupted code
        |
        v
Next character: save a fresh frame in the same locations
```

This explains why the frame cannot simply be filled with a lasting block of attacker data. Each interrupt rebuilds it. A byte written into the frame still affects that interrupt's return, but the next interrupt saves fresh state over the same locations.

While the stream crosses saved registers and status, its bytes reproduce the expected values so that execution can continue. The payload lies earlier in memory, outside this repeatedly rebuilt area, so it remains there.

Because the ARM stack grows downward, the overflow walks upward from the buffer — across `main()`'s frame, which never returns while the power-up routine waits, and on into the IRQ stack. The waiting power-up routine's own frame sits below the buffer and is never touched.

The second-to-last character reaches the lowest byte of the saved return address and sets it to `0x88`, returning that interrupt to the start of the wait loop. The next character causes another interrupt and a fresh frame. It changes the second byte of that new return address from `0x2e` to `0x98`.

For one of the possible return locations, the change looks like this:

```text
Saved address bytes, in memory order:

Before:  88 2E 82 00    -> resume at 0x00822E88
After:   88 98 82 00    -> resume at 0x00829888
            ^^
       Only this byte changes in the final interrupt frame
```

In this representation, the least significant byte is stored first. The example shows why changing the second stored byte redirects execution to a different part of the firmware while preserving the rest of the address.

The foreground code repeatedly checks a flag while waiting for reception to finish. The IRQ entry stores `LR` minus 4, the address of the next instruction, not the interrupted one. In this build the saved values ended in `88`, `8c`, or `90`. That set fits a three-instruction loop whose last instruction branches back to `0x00822E88` while the flag stays clear, so `0x00822E94` is not saved. The document does not include that loop's disassembly. Returning once to `0x00822E88` does not remove the variation: one SIM character spans many thousands of CPU cycles at the default SIM rate, so the foreground loop turns many times between characters and the next interrupt can catch any of the three instructions regardless of where the previous one returned. The destination selected by the final byte must work for all three.

The stream's length determines which byte in memory is overwritten. Arrival timing determines which of those three return addresses was saved. These are separate constraints.

The interrupt return sequence first pops the saved status word and writes it into `SPSR` with `msr SPSR_cxsf`, then ends with `ldmia sp!, {pc}^`. That final instruction loads the saved return address into the program counter and, because the register list includes `pc` and the `^` suffix is present, copies `SPSR` into `CPSR` as it does so. The `^` suffix does not itself pop the status word off the stack. The altered return address is therefore used as the next execution address, and a corrupted saved status byte would reach the processor status on that same return. In the demonstrated stream those status bytes reproduce the expected value, so only the return address changes. The instruction itself is unchanged.

## First proof: a landing pad of our own

The first demonstration answered whether the stream could really reach and redirect a saved interrupt return. We built a test image containing a marker routine and three branches to it:

```text
0x00820088   B marker
0x0082008c   B marker
0x00820090   B marker
                |
                v
        Marker routine in the test image
```

Here `B marker` means an unconditional branch to the marker routine. The test image was built so that its wait loop returned to these same three addresses; the added marker and branches were placed to keep that alignment. The final stream byte changed the second byte of the saved address to `0x00`. Whichever of the three return locations the interrupt produced, execution reached a branch to the same marker.

These branches were deliberately added to the test image. The stream carried no executable payload. This demonstrated control of the return path and established the mechanism for the next experiment.

## Second proof: existing instructions lead to our code

The melody run uses the same partial return overwrite, this time selecting `0x98`. The resulting destinations are `0x00829888`, `0x0082988c`, and `0x00829890`, all inside the closing part of the clean image's `memcpy` function.

This sequence was found in the firmware's disassembly. It was not sent by the card or added to the image. A short sequence of existing instructions reused this way is often called a gadget.

The three addresses are close together, but proximity alone is not enough. From `0x00829888` to the first `pop` is 88 bytes, 22 ARM instructions, and the two `pop` instructions are 32 bytes apart. This tail contains conditional instructions, so the path depends on the registers and status flags restored from the wait loop. The three addresses were treated as one landing zone: the recorded run demonstrated the chain through one of them, and the shared tail was relied on for the other two. This document does not reproduce an instruction-by-instruction flag trace for each entry, so that part rests on the recorded run and the disassembly rather than on a listing a reader can recheck here.

Selected instructions from that function, at their original addresses:

```text
Enter memcpy at 0x00829888, 0x0082988c, or 0x00829890
        |
        v
... existing instructions in the memcpy tail ...
        |
0x008298e0   pop {r5, r6, r7, r8}
        |
... intervening existing instructions ...
        |
0x00829900   pop {r0, r4, pc}
```

Other instructions execute between the two `pop` operations. A `pop` reads successive four-byte values from the stack into the named registers, then advances the stack pointer past them. The stack pointer, `sp`, marks where these reads begin. Loading a value into `pc` changes the next instruction address, so `pop {r0, r4, pc}` performs the jump as part of the load. No separate branch instruction has to be inserted.

There are also two stack contexts involved. The saved return address we changed was on the interrupt stack. Once the interrupt return restores the interrupted processor mode, the `memcpy` instructions use the foreground stack, still positioned in `calypso_sim_powerup`, the SIM power-up routine. We entered `memcpy` near its end without making a normal call to it, so it is interpreting another function's stack as its own saved values.

The reads work out as follows:

```text
First pop: {r5, r6, r7, r8}

SP -> 0x0083f7c0   Four words already on the power-up routine's stack
                   This starting SP was measured in this build. It is not
                   derived from the stack-top constants alone.
                   Read these four words and advance SP

Second pop: {r0, r4, pc}

SP -> 0x0083f7d0   Saved word before the ATR  -> r0
      0x0083f7d4   ATR bytes 0..3             -> r4
      0x0083f7d8   ATR bytes 4..7             -> pc

pc now holds the payload address, so execution continues there.
```

In a normal call, the closing instructions of `memcpy` would read values saved for that function. Here, its final `pop` reads locations already occupied by the ATR. Bytes 4 through 7 become the word loaded into `pc`.

This explains the connection between the overflow and the jump: the buffer was already at those stack addresses, the stream filled it with chosen bytes, and the `pop` instructions advanced the stack pointer until they read those bytes. The memory layout itself stayed fixed.

We therefore affect the existing instructions in two ways: the changed interrupt return selects where execution enters them, and the received data supplies the address their final `pop` loads. Their machine-code bytes remain unchanged.

## The working ATR and the code behind it

The final successful melody run described here uses this 11-byte ATR. Byte positions count from zero:

```text
Position:  0  1  2  3  4  5  6  7  8  9 10
ATR:      3B 18 11 31 F4 F7 83 00 13 67 43
                       ^^^^^^^^^^^
                       Payload address: bytes 4..7
```

The four bytes `F4 F7 83 00` represent `0x0083F7F4` in the CPU's byte order. They sit in the ATR's historical bytes, a data portion that this receive path stores without interpreting. Later, the reused `pop` interprets the same bytes as an execution address.

The code itself is 548 bytes long. It arrives after the 11-byte greeting and some filler, beginning 32 bytes into the stored stream at `0x0083F7F4`. This is beyond the original 20-byte array, in RAM reached by the overflow. The greeting supplies the pointer; the later stream supplies the instructions at that address.

The complete layout is:

```text
Stream offset       Contents

0x000 .. 0x00a      11-byte ATR; bytes 4..7 hold the payload address
0x00b .. 0x01f      Filler
0x020 .. 0x243      548-byte payload
0x244 .. 0x3f3      Filler across unused IRQ stack below the live frame
0x3f4 .. 0x417      Expected live-frame bytes: saved registers and status
0x418              Return this interrupt to the wait-loop head
0x419              Change the next return's second byte to 0x98
```

Each character is stored in this layout before the pointer advances. By the time the final character triggers the hijack, both the full payload address and the payload code are already present in RAM. Nothing on this platform marks that RAM as non-executable: the ARM7TDMI has no memory-management unit or execute-disable separating code from data, so bytes written by the stream are fetched as instructions by hardware design, not by a firmware policy.

An earlier attempt failed because we assumed the foreground stack pointer was already at `main()`'s frame. It was still one call deeper, in the power-up routine. ATR bytes 4 through 7 contained the old greeting's filler:

| Attempt | ATR bytes 4–7 | Address read into `pc` | Outcome |
|---|---|---|---|
| Earlier attempt | `A0 73 BE 21` | `0x21BE73A0` | Console reported `~21BE73A0ABORT` |
| Final successful run | `F4 F7 83 00` | `0x0083F7F4` | Execution reached the payload |

The abort exposed which stack slot the final `pop` actually read: the printed address is not mapped RAM on this build, so loading it into `pc` raised a prefetch abort, and the printed value is exactly what the `pop` loaded. Putting the payload address in that slot, through the ATR, corrected the attempt. The failed greeting is debugging history; the full ATR shown above belongs to the successful run.

## The card side: SIMtrace2

SIMtrace2 acts as the card, with a Python program on the host supplying data over USB. The phone receives that data through its physical SIM interface.

ISO/IEC 7816-3 bounds the ATR, and after it T=0 is a command-response protocol initiated by the reader. An ordinary commercial SIM is built around that behavior: it emits a bounded ATR and then waits for reader commands. It does not emit the unsolicited 1,050-character stream used here, which is why the card side had to be a modified emulator rather than a stock card. The stock SIMtrace2 card-emulation (cardem) firmware follows the card side of the same rules — it sends its configured ATR and then waits for APDUs — so it had no way to emit the raw continuation either; its firmware was modified to do exactly that. These changes were on the emulator; the successful melody run used the clean OsmocomBB image on the phone.[^sim-protocol]

The emulator sends the 11-byte ATR followed by 1,039 additional characters. The phone's unchecked receive path keeps storing them as one stream. Delivery must keep the phone in its receive wait until the final character arrives; the exact handset timeout was not measured.

The successful chain, from the sender to execution, is:

```text
Python sender on the host
        | USB commands and data
        v
Patched SIMtrace2 card emulator
        | 11-byte ATR, then 1,039 raw characters
        v
Phone's SIM receive handler
        |
        +--> ATR bytes 4..7, already chosen by the sender, land in RAM as the payload address
        +--> Later stream bytes land in RAM as the payload instructions
        |
        v
Final character alters one byte of saved interrupt return
        |
        v
Interrupt return loads the altered address into PC
        |
        v
Existing memcpy tail executes
        |
        v
pop {r5, r6, r7, r8} advances the foreground stack
        |
        v
Remaining memcpy instructions reach pop {r0, r4, pc}
        | PC reads the full address from ATR bytes 4..7
        v
Payload at 0x0083F7F4 executes from RAM
        |
        v
Buzzer plays the tune; serial markers repeat
```

This shows the two separate transfers. The partial overwrite reaches existing firmware code. The later `pop` loads a complete address and reaches the stream's code.

## The payload and the run

The payload first disables interrupts, masks the SIM interrupt source, and disarms the watchdog timer that could reset the phone. It moves the stack to unused RAM, configures the Calypso's PWT tone generator and buzzer output, then plays its note table.

The hardware tone generator produces each pitch; software times when each note starts and stops. The payload prints `FALLOUT2`, plays the melody, prints `DONE`, pauses, and repeats. The observed cycle lasts roughly eight to ten seconds.

Two setup failures preceded the successful run. SIMtrace2 could retain a stale ATR when the SIM interface was already powered; the working setup reconnected the emulator and configured the ATR before presenting the card. A key press could also power the SIM down. The final sequence left the phone at the OsmocomBB menu loader with the SIM off, armed the sender, and then launched the layer1 firmware.

The sender log recorded the reset release and delivery of the continuation. These excerpts show the start and completion:

```text
<- CONFIG confirmed
...
[*] reset released; ATR=11 bytes, queueing raw tail in 0 ms
...
[*] tail sent; holding for 20 s
```

That log records the stream being handed to the emulator. On the handset, the evidence was the audible Super Mario theme and the repeating `FALLOUT2` and `DONE` messages. The phone kept executing the payload.

## Ethics and scope

This work is a controlled firmware research demonstration. Reproduction should be limited to equipment the researcher owns or has explicit permission to test. The demonstrated delivery uses a wired SIM connection and requires physical access to the handset, emulator, and host computer.

The attack stream is not something an ordinary commercial SIM produces: a compliant card sends a bounded ATR and then speaks only when the reader speaks, which is also why the card-emulation firmware had to be modified rather than a stock card used. The demonstrated delivery still requires direct control of the SIM interface. The phones are old and no longer sold in the broad market. The layer1 research firmware has no on-device user interface beyond a static display — the OsmocomBB menu app is a separate loader, not part of this firmware path. Security hardening is not a stated goal of OsmocomBB; the developers have been notified of this specific overflow by email. 

In the configuration demonstrated here, the attack has no remote delivery path. It requires physical access to the handset, a modified card emulator, and a direct SIM connection. Nothing in this work shows an over-the-air trigger or a path that does not already control the SIM interface. 

[^sim-protocol]: ISO/IEC 7816-3 limits the ATR to 33 bytes. After the ATR, T=0 is reader-initiated: the card does not send unsolicited data. An ordinary commercial SIM will not emit the 1,050-character stream used here, and the stock cardem firmware — which implements the card side of the same protocol — likewise sends only its configured ATR before waiting for commands, which is why its firmware had to be modified. The clean OsmocomBB phone-side firmware was used unchanged. Two separate facts are easy to conflate: the phone's 20-byte ATR buffer is already smaller than the 33-byte legal maximum, so even a fully conforming long ATR overflows it by a few bytes; the 1,050-byte stream is a much larger, protocol-violating extension used to reach the interrupt frame. Compliance describes normal card behavior, not a physical enforcement boundary.
