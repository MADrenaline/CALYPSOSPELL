# The Card Said Hello

A Motorola C123, running FreeCalypso, played ten notes because its SIM driver trusted the card too much.

The phone is old. Small screen, keypad, a buzzer, and a SIM slot. When it powers the card, the card answers first with a short greeting called the ATR. The driver copies that greeting into a small box on its stack, then calls a function to say "a card is in."

We made the greeting too long. The extra bytes spilled past the box and onto the stack, where we had put a tiny program. We also moved the "card is in" function so it pointed at that program. The buzzer played ten notes from the Super Mario Bros. theme, went quiet, and the screen stayed on until the battery came out.

---

## What was on the bench

```
  phone  ---- SIM socket ----  SIMtrace2
    |                            |
    | debug jack                 | USB
    v                            v
  serial log                  Raspberry Pi
```

- The phone ran FreeCalypso Magnetite, which is the liberated TI firmware. Due to the liberated nature of the project no hardcore reversing was needed. The bugs are in the stock SIM driver, not in anything we added: both vulnerable lines exist word for word in the public source tree, and our changes were logging only.
- The SIMtrace2 pretended to be the SIM. A small patch let it send bytes when a real card would have stayed quiet, and let it send a greeting longer than usual. The stock card-emulation firmware refuses greetings longer than the standard 33 bytes, so the patch was required.
- A Python script on the Pi played along as a normal card, then sent the two bad messages.
- The program on the card was 166 bytes. It only drives the buzzer, then loops forever.

The processor has no memory protection, and the stack can be executed as code. That is normal for this generation of phone. It is why bytes copied onto the stack can later run.

---

## What a card is supposed to do

The phone is in charge. It powers the card, clocks it, and asks questions. The card answers.

```
phone turns the card on
        |
        v
card sends a short greeting (the ATR)
        |
        v
phone asks something
        |
        v
card answers, then sends two status bytes
```

Two status bytes is the whole idea of the first bug. The driver keeps a two-slot box for them, plus a finger that says which slot is next. A short distance behind that box, in the same block of memory, sits the address of the "card is in" function.

```
[ status 1 ] [ status 2 ] [ finger ] ···· [ "card is in" function ]
                             (field padding elided)
```

A normal card fills the two slots and stops. This card did not stop.

---

## Step 1. Move the function pointer

The driver stores each arriving status byte like this:

```c
p->rSW12[p->SWcount++] = rx;
```

Read it as: put this byte in the slot the finger points at, then move the finger forward. The box has two slots. Nothing checks that the finger is still inside the box.

So a third byte lands on the finger itself. We chose the value 6, because the function pointer sits 6 bytes after the start of the status box. The published structure puts it there on its own; our measurement of the running build agreed.

```
on the wire:   9F   20   06    05 C6 01 01
                |    |    |     |
                slot slot new   the new function address,
                one  two  finger  aimed at our program
```

`9F 20` looks like an ordinary status. `06` is the trick. The four bytes after it are the address of our program, written least-significant byte first, with the bottom bit set so the interworking call on this build lands in Thumb state.

The phone's own log showed the stores, in order: two normal bytes, then the finger overwritten with 6, then four bytes written where the function pointer lives.

One honest limit: that C line both reads and updates the finger in the same step, which C does not fully define. This build used 6 as the next slot. Another compiler could do something else. We measured this binary. We did not prove it for every build.

The pointer stays wrong until the driver registers its callbacks again or the phone reboots. The phone only needs to be fooled once.

---

## Step 2. Put the program where the pointer points

When the greeting arrives, the driver does this:

```c
cP->AtrSize = p->rx_index;

for (i = 0; i < cP->AtrSize; i++)
    cP->AtrData[i] = p->rbuf[i];
```

`AtrData` is a 33-byte box on the stack. `rx_index` is simply how many bytes showed up. There is no "stop at 33."

```
low memory
+----------------------+
| 33-byte greeting box |   copy starts here
+----------------------+
| the rest of the      |   copy keeps going, through
| stack frame          |   saved state and return addresses
+----------------------+
high memory
```

We sent 168 bytes: a two-byte header, `3B 18`, then 166 bytes of program. The header lands in the first two slots of the box, so the program starts at the third byte. That is exactly where step 1 aimed the function pointer.

The log later said the copy length was `0xA8` (168), and a dump of the saved registers already contained our bytes. The box had overflowed.

Because the copy walks over the frame's saved state, the program must not return. It ends in a loop instead.

The phone actually reads the greeting twice. The first time is a voltage check: the same unchecked copy happens, but nothing is called. The phone then switches voltage, resets the card, and reads the same greeting again. The call happens the second time. That is why there is a quiet moment after we ask the phone to start the SIM.

```
ask the phone to start the SIM
        |
        v
first greeting: copied, nothing runs
        |
        v
phone switches voltage and resets the card
        |
        v
second greeting: copied, then the phone calls our pointer
```

---

## How the card got to speak out of turn

A normal card emulator only answers a question. It cannot blurt something out between questions, and it will not send a 168-byte greeting.

The patch adds one gated path: if the card is powered, clocked, out of reset, and idle, the Pi may ask it to transmit a raw burst. The patch also allows a longer greeting.

The script does only two unusual things.

```python
# step 1: seven bytes while the phone is between commands
self.request_raw_tx(bytes([0x9F, 0x20, hijack]) + insertfunc)

# step 2: greeting = two header bytes + the program
self.set_atr(bytes([0x3B, 0x18]) + program)
```

It waits until six normal answers have gone by and the line has been quiet, so the burst lands in the gap. The two numbers it needs — how far the pointer sits from the status box, and the stack address to aim at — come from the phone's own log on that boot. A new boot can move the stack address. The program itself does not care: it finds its own data relative to where it is running.

---

## What the program does

The Calypso chip has a buzzer with three knobs: volume, on/off, and pitch. The program turns the volume up, then walks a table of notes.

```
read a note
    |
    +-- "the end"  -> buzzer off, loop forever
    +-- silence    -> just wait
    +-- a pitch    -> play it, wait, stop, short gap, next note
```

Ten notes, then silence. The loop is the last instruction on purpose. It also keeps this task busy, so the task that prints the serial log never gets another turn. That is why the log dies in the middle of a line while the speaker is still going.

---

## What we actually saw

1. Clean boot. The "card is in" pointer still held its normal value.
2. A calibration command printed the stack address for this boot. We aimed the pointer at that address plus a few bytes.
3. After six normal answers, the Pi sent `9F 20 06` and the four address bytes. The phone logged each store.
4. The Pi switched the greeting to 168 bytes.
5. We asked the phone to start the SIM. It copied the long greeting once during the voltage check, reset the card, and copied it again.
6. The serial log stopped mid-line. The buzzer played ten notes, in order, over a few seconds, then went quiet. The screen stayed lit until the battery was pulled.

The log shows the pointer being overwritten and both copies of the long greeting. It does not show the call itself, because the program takes over before that line is printed. The ordered notes are what show the call happened: they only exist in the program, and they played in the order the table lists them.

---

## The whole chain

```
measure where the stack greeting will land
        |
        v
between two commands, overwrite the "card is in" pointer
        |
        v
next startup, copy a too-long greeting onto that stack
        |
        v
phone calls the pointer, which now points into the greeting
        |
        v
ten notes, buzzer off, loop forever
```

Two separate mistakes, neither useful alone. The first lets the card choose an address. The second lets the card choose the bytes at a stack address. The phone then calls the first address and passes it the second.

---

## Note

The payload plays a tune. After the last note the buzzer was off, the screen was still on, and the SIM task was still spinning, avoiding the crash.
We modified the firmware only to add circular-buffer logging logic and to print out crucial addresses to make our lives easier — something not found out there. We built our own version for experimentation; the driver's vulnerable paths were left exactly as shipped. The phone is an out of market old school version of Motorola using Calypso TI, hard to find in todays' market.
The software is a no-UI "liberated" free-for-all research firmware based on Nucleus PLUS. It works on TI Calypso phones, of the GSM era, long gone from the market. The experiments need physical access and strictly patched Card Emulation firmware to bypass production SIM standards.
