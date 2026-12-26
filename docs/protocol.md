# Protocol library

The protocol library (version 0.1.0) is header-only C++11. Its implementation
lives in `components/desk_uart/desk_protocol` and does not depend on ESPHome.
It requires no heap allocation, exceptions, RTTI, I/O or platform clock.

Link the `desk_protocol` CMake target from the checkout's `lib/desk_protocol`, or add
`components/desk_uart` to your include path and use `desk_protocol/*.h`.
For a standalone copy, copy the `desk_protocol` directory and add its parent
to your include path. Each header resolves its dependencies within that directory.

Run `pio pkg pack .` at the repository root to package the library using
`library.json`. The package contains the portable headers and does not compile
the ESPHome adapter. There is no CMake install rule.

Extension sections use the controller firmware codes listed in
[firmware versions](firmware-update.md#firmware-versions).

Contents:

- [Headers](#headers)
- [Framing](#framing)
- [Known messages](#known-messages)
- [Controller identity](#controller-identity)
- [Parameter selectors](#parameter-selectors)
- [Controlled braking](#controlled-braking)
- [Load-limit builders](#load-limit-builders)
- [Coordinates and state](#coordinates-and-state)
- [Height profiles](#height-profiles)
- [Preset settings transaction](#preset-settings-transaction)
- [Temporary target transaction](#temporary-target-transaction)
- [T-key timer transaction](#t-key-timer-transaction)
- [TB01 timer and buzzer transaction](#tb01-timer-and-buzzer-transaction)
- [TR01 motion trims](#tr01-motion-trims)
- [Display settings](#display-settings)
- [Test fixtures](#test-fixtures)

## Headers

Each header includes the one it builds on, so including `presets.h` also makes
`target.h` and `protocol.h` available.

| Header                                | Depends on                      | Responsibility                                                                                                                                          |
| ------------------------------------- | ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `desk_protocol/height_profile.h`      | standard headers only           | Shared display/position conversions, mathematical profile checks and the existing T150 control policy                                                   |
| `desk_protocol/protocol.h`            | `height_profile.h`              | Framing (`encode`, `Parser`), command builders, typed decoders, `metric_display`, and the small helpers `HeightMonitor`, `AckTracker` and `ButtonPulse` |
| `desk_protocol/target.h`              | `protocol.h`                    | Metric target conversion (`metric_target_raw`), typed parameter reads, and the `TemporaryPreset` transaction used for target height and keep-awake      |
| `desk_protocol/target_detection.h`    | `direct_target.h`, `identity.h` | Read-only stock/DT02 backend selection for the supported identity                                                                                       |
| `desk_protocol/direct_target.h`       | `protocol.h`                    | Strict DT02 GET/SET with pending-brake output                                                                                                           |
| `desk_protocol/uart_observation.h`    | standard headers only           | Cumulative diagnostics; no motion decisions                                                                                                             |
| `desk_protocol/presets.h`             | `target.h`                      | Preset height conversion (`preset_height`), preset reads, and the `PresetSettings` read/write transaction                                               |
| `desk_protocol/timer.h`               | `protocol.h`                    | The `TimerSequence` T-key transaction                                                                                                                   |
| `desk_protocol/custom_timer_buzzer.h` | `protocol.h`                    | TB01 capability discovery and custom timer/buzzer transactions                                                                                          |
| `desk_protocol/motion_trim.h`         | `protocol.h`                    | TR01 trim reads and token-bound updates                                                                                                                 |
| `desk_protocol/identity.h`            | `protocol.h`                    | Bounded text-identity query builder and fixed-width ASCII decoder                                                                                       |

The caller obtains outgoing frames from `take_frame()` or a `begin()` output
argument and transmits them. It feeds received frames to `accept()` and calls
`tick()` with its monotonic clock. Transaction classes do not perform I/O,
persist data or retry writes or movement.

## Framing

`FA | kind + arguments + XOR | FD`. XOR covers the decoded kind and arguments.
Reserved body/checksum bytes FA, FD and FE are preceded by FE without otherwise
changing the byte. The parser accepts unknown kinds but typed decoders require
exact lengths.

`Frame` contains kind and arguments **without checksum or delimiters**. Its
maximum length is 64 bytes. `Packet` is an encoded wire buffer of at most 133 bytes.
This is an implementation limit, not a discovered maximum of the device protocol.
The library parser reports bad length, checksum and overflow. Unescaped FA
resynchronizes; an incomplete frame expires after 250 ms between bytes. Call
`expire(now)` when no bytes arrive if immediate timeout handling is needed.

`DeskUART` sends commands with `encode_resync()`, which adds an extra FA:
`FA FA kind ... FD`. If an interrupted frame left the controller waiting for
an escaped byte, the first FA completes that escape and the second starts the
new frame. `encode()` retains the original single-FA form.

Use the updated ESPHome adapter with RS01 R7. The controller has no receive
timeout. With a single-FA sender, the next command can merge into an interrupted
frame and be lost, including Stop. A merged kind 19 frame can pass its checksum
and write a preset or load-limit value. R7 adds no kind 19 length check, so
updating the controller firmware alone does not resolve this case.

R7 accepts kind 17 only with a four-byte body for selector 1 or a three-byte
body for other selectors. These lengths exclude XOR. Other lengths produce
the controller's existing length error. Valid escaped data is unchanged.

Supply monotonic milliseconds as uint32. Timing comparisons use unsigned
subtraction and handle wraparound; call the helpers regularly, not after an
entire 49.7-day counter cycle without observations. The library is single-threaded;
serialize accesses from interrupt/task contexts in the transport adapter.

## Known messages

Message kinds, parameter selectors and wire bytes below are hexadecimal. Frame
lengths, button numbers and timing values are decimal unless marked otherwise.

| Purpose                           | Kind | Frame length, excluding XOR | Interpretation                                               |
| --------------------------------- | ---- | --------------------------: | ------------------------------------------------------------ |
| Query status                      | A1   |                           1 | No arguments                                                 |
| Status response                   | A2   |                           4 | coarse state, sequence BE16                                  |
| Schedule telemetry                | 13   |                           7 | channel, zero, period BE16, auxiliary zeros                  |
| Schedule acknowledgment           | 14   |                           6 | auxiliary echo, reserved byte, sequence                      |
| Height/load response on channel 2 | 05   |                          32 | Load at offsets 3–4, Q at 19–20, sequence at 30–31; all BE16 |
| Parameter read                    | 15   |                           4 | selector, two zero bytes                                     |
| Parameter value                   | 16   |                           6 | selector, value BE16, sequence BE16                          |
| Button override                   | 17   |                           3 | selector, 1 pressed / 0 released                             |
| Controlled brake                  | 17   |                           4 | selector 01, echo 00, action 00; own `stop()` builder        |
| Button acknowledgment             | 18   |                           6 | selector, value, reserved byte, sequence                     |
| Parameter write                   | 19   |                           4 | selector, value BE16                                         |
| Parameter acknowledgment          | 1A   |                           5 | selector, result byte, sequence BE16; no extra reserved byte |

`decode_height()` returns the filtered load field as `Height.load_raw`, without
scaling. Offsets above start at the decoded kind byte and exclude framing and
checksum bytes. Physical load units are unknown.

Builders expose telemetry channels 2 and 3. Period FFFF disables a channel;
period 0 is rejected. The ESPHome adapter uses only channel 2 at 500 ticks.
Channel 3 has additional controller state gates and peer requests. Use channel 2
for the supported adapter; other channels need further validation.
Button selectors are UP 3, DOWN 4, M 5, presets 1/2/3 at 6/7/8, T at 9.
Selector 1 is exposed only as the fixed four-byte `stop()` builder. Selector 2
and reset/save/bootloader commands remain absent. `button()` still rejects both.

Wire examples:

```text
FA A1 A1 FD                         status query
FA 13 02 00 01 F4 00 00 E4 FD       channel 2, period 500
FA 13 02 00 FF FF 00 00 11 FD       channel 2 off
FA 19 1F 00 08 0E FD                preset 3 raw value 8
FA 17 08 01 1E FD                   preset 3 press
FA 17 08 00 1F FD                   preset 3 release
FA 17 01 00 00 16 FD                direct controlled brake
```

## Parameter selectors

Parameters are read with kind 15 and written with kind 19. A read is answered
by a kind 16 value; a write is answered by a kind 1A acknowledgment whose result
byte is zero on acceptance. Only the selectors below are used by the library.

| Selector     | Meaning                                                   | Access in the library     | Builder or reader                                              |
| ------------ | --------------------------------------------------------- | ------------------------- | -------------------------------------------------------------- |
| 0B           | Height scale coefficient A, expected 24                   | Read only                 | `read_target_parameter`, `PresetSettings`, `TemporaryPreset`   |
| 0C           | Height scale coefficient B, expected 39                   | Read only                 | as above                                                       |
| 0E           | Upward load limit, raw units                              | Read and write            | `read_load_limit`, `write_load_limit` with `LoadLimit::Upward` |
| 0F           | Downward base load limit, raw units; also used for homing | Read and write            | `LoadLimit::DownwardBase`                                      |
| 10           | Alias of the 0F write target                              | Not exposed; rejected     | —                                                              |
| 17           | Integer position counter                                  | Read only; never write it | `read_target_parameter`, keep-awake in `TemporaryPreset`       |
| 1D / 1E / 1F | Preset 1 / 2 / 3 raw position                             | Read and write            | `read_preset_raw`, `write_preset_raw`; selector = 0x1C + slot  |

Every transaction that maps centimetres to raw coordinates first reads 0B and
0C and stops if they are not 24 and 39. Raw preset and position values are
controller coordinates, not centimetres.

## Controlled braking

`desk_protocol::stop()` returns body `17 01 00 00`. Encode and transmit it using
the caller's transport. The final zero is required; this is not a simulated
button press/release. `AckTracker.begin(0x18, 1, 0, now)` can track its response.
ACK18 echoes the preceding zero, not the final action byte, and proves neither
that the state guard passed nor that the desk has stopped.

The command clears an internal gate and calls the soft-braking helper in the
normal movement state. It adjusts the target in the current direction rather
than cutting PWM. Repeated transmission can recalculate that target. Braking
also depends on the controller mode and pending button events. The portable builder has no latch or motion policy;
those belong to the caller. ESPHome adds a temporary stop interlock. It clears
only after the ACK, preset cleanup and at least two seconds since braking.
The adapter starts a new height history at the brake. It requires unchanged
raw Q for 1.5 seconds, gaps of at most 750 ms and a latest sample no older
than 750 ms. Communication and restoration faults keep controls blocked.

Stop requests controlled deceleration, not an emergency stop. The desk can
continue travelling while slowing down. No fixed stopping distance is assumed.

## Load-limit builders

`LoadLimit::Upward` selects 0x0E; `LoadLimit::DownwardBase` selects 0x0F.
`read_load_limit(limit, frame)` builds body `15 selector 00 00`.
`write_load_limit(limit, raw, frame)` builds `19 selector value-BE16`.
`decode_load_limit` accepts only exact six-byte kind 16 replies for these
selectors, returning the raw value and sequence. All lengths exclude XOR.
Unknown selectors and 0x10 are rejected. The latter aliases the downward write
target, not its read.

The portable helpers encode the full uint16 range and have no I/O or automatic
policy. The ESPHome number controls restrict user input to integers 1..65535,
read initial values first, and check writes by readback. Neither range is a
validated operating envelope. No automatic nonvolatile-save command is sent.

Normal downward protection compares load against `base+1200`; homing compares
against the same base. `downward_motion_cutoff(base)` returns a uint32 to avoid
16-bit overflow in that explanatory sum. It does not set an independent limit.

Downward adjustment remains experimental. See
[supported features and testing](validation.md).
Read replies carry no request ID, so late identical responses remain ambiguous.

## Coordinates and state

Q is not a centimetre target. `metric_display(Q)` implements the metric
display mapping: Q+725 in tenths of cm, with Q=4..7 mapped to 730 and Q=457..459
mapped to 1188. Values below 1000 retain one decimal; values at or above 1000
are truncated to whole centimetres. Both the pre-display value and actual
displayed tenths are returned. This function does not detect the panel's unit
mode. The ESPHome adapter can independently present inches via `display_unit`;
it divides the value before metric display truncation by 2.54 and converts
inch inputs back to cm before calling the existing target/preset helpers.

The current raw preset builder validates only slot 1..3 and wire width. The
controller may later autosave the modified slot. Apply the configured height
limits before converting a user input to a raw preset value.

Status 0 aliases multiple internal modes and does not prove stationary motion.
An ACK proves handler reception, not physical action, stopping, or persistence.
Parameter reply 1A is one byte shorter than 14/18. For example,
`FA 1A 1F 00 01 19 1D FD` carries a result byte and sequence without the extra
reserved byte used by 14/18.
`AckTracker` matches kind and echo fields for one outstanding request. Because
the outbound request carries no transaction ID, late identical ACKs cannot be
fully disambiguated. It does not retry commands. Poll `expired(now)` even when
unrelated or late frames are received.

`HeightMonitor` marks samples stale after 3000 ms. While fresh it rejects duplicate
and backwards sequence numbers so replays do not keep the link fresh. After
expiry the sample stays stale across clock wrap until a new frame is accepted.
That frame can start a new sequence epoch after a controller restart.

## Height profiles

`HeightProfile::known_t150()` supplies the configured profile used by ESPHome,
`TemporaryPreset` and `PresetSettings`. The existing `metric_display`,
`metric_target_raw` and `preset_height` functions remain shorthand for it.
Channel-2 telemetry already contains Q; `display(Q)` applies only the display
mapping. Integer preset coordinates pass through `scaled_q(raw, q)` first,
using separate binary32 multiplication and division before truncation.

The built-in command policy retains heights 73–118 cm, target/preset coordinates
8..740 and keep-awake coordinates 6..740. Keep-awake preserves the exact raw
position. `target_raw()` keeps the existing deterministic selection, including
raw 8 at 73 cm. Requests for 73.1 and 73.2 cm still select raw 10 and 12, both
within the 73 cm display plateau.

Research profiles have three separate checks: the caller's extraction-supported
flag, `assess(boot_a, boot_b).mapping_usable`, and control approval. Assessment
requires known boot coefficients matching current coefficients; UART reads of
current A/B alone do not establish the boot values. It checks the integer
coordinate domain and monotonic display mapping. A research profile cannot
start target, keep-awake, preset-settings or recovery transactions, even when
its mathematical checks pass. Imported recovery backups remain in memory. The configured built-in profile does not identify
the firmware running on a connected controller.

`inverse_candidates()` returns every matching integer coordinate as a range and
count. It reports no candidates for gaps such as 73.1/73.2 cm. These candidates
precede the firmware's directional +7/-6 adjustments. `motion_target()` models
those adjustments for integer current positions. Actual position may be
fractional, so a truncated UART reading cannot predict the branch. The helper
does not change outgoing commands or predict physical stopping height.

The optional [firmware reader](firmware-export.md#firmware-profile-diagnostics)
uses `firmware_profile.h` to recognize the pinned application structure and
extract five scalar values. Its result can construct only a research profile;
it does not select the adapter's configured profile. Alternate YAML profiles
and physical acceptance of additional ranges remain separate work.

## Preset settings transaction

`desk_protocol/presets.h` reads and edits stored preset heights without
recalling a preset or moving the desk.

`read_preset_raw(slot, frame)` builds a parameter read for slot 1..3.
`preset_height(raw, tenths)` converts a stored raw value to tenths of a
centimetre using the same metric profile as `target.h`: raw 8..740 is scaled by
24/39 and passed through `metric_display()`. It returns the value before the
panel's whole-centimetre rounding, so a stored 104.6 cm is reported as 1046,
not 1040. Values outside 73.0–118.0 cm are rejected.

`PresetSettings` runs one read or one write at a time:

- `begin_read(slot, now)` reads scale A and B, then the preset.
- `begin_write(slot, tenths, now)` converts the height with
  `metric_target_raw()`, reads scale A and B, writes the preset once, waits for
  its 1A acknowledgment and reads the value back.

```mermaid
stateDiagram-v2
    [*] --> ScaleA: begin_read / begin_write
    ScaleA --> ScaleB: 0B = 24
    ScaleB --> Read: 0C = 39, reading
    ScaleB --> WriteAck: 0C = 39, writing
    WriteAck --> Verify: 1A result 0
    Read --> Done: value received
    Verify --> Done: value received
    ScaleA --> Done: wrong scale, timeout or cancel
    ScaleB --> Done: wrong scale, timeout or cancel
    WriteAck --> Done: rejected, timeout or cancel
    Done --> [*]: take_result()
```

Each step has a 700 ms timeout. `take_result()` returns the slot, whether it
was a write, success, whether a value is known, the raw value and an error text,
and returns the transaction to idle. A readback mismatch is reported as an error
but still carries the actual value, so the caller can show what the controller
holds. Timeout or `cancel()` does not undo a write that was already transmitted,
and no EEPROM-save command is sent. The controller can still autosave the edit.

## Temporary target transaction

`desk_protocol/target.h` adds the platform-independent `TemporaryPreset` state
machine, typed reads for selectors 0B/0C/17/1F, and bounded metric target conversion.
`metric_target_raw()` uses A=24, B=39 and bounds 73.0–118.0 cm. Raw 8 is the
calibrated 73.0 reference; otherwise the candidate is ceil((10*cm-725)*39/24).
The controller applies its direction-dependent recall correction internally.

The caller drains `take_frame()`, feeds replies through `accept()`, and supplies
its monotonic clock, fresh/deduplicated telemetry and raw-Q stability to `tick()`.
Both preset state machines ignore replies until the transport takes the
corresponding request. Send each frame immediately after taking it. The wire
protocol cannot distinguish a delayed or still-buffered matching reply after that point.
`Backup` requires durable storage before `commit(true)`. `Recall` requires a
separate bounded preset pulse and `recalled()`. `take_brake()` requests the
transport's priority stop path. `ClearJournal` hands completion to the caller's
storage policy. ESPHome retains the backup after RAM restoration or a matching
recovery read; only explicit acceptance clears it durably.
`recover()` reinstates a pending record without sending anything; explicit
`restore_backup()` requests explicit restoration, never motion. It requires two
stable reads with different receive sequences before replacing a non-original
value. The adapter uses this method for its Restore button. `retry_restore()`
retains the strict automatic-restoration path, which refuses a third value.
`check_recovery()` reads without overwriting an ambiguous value. `accept_current()` reads preset 3 twice
with different receive sequences; matching values allow the caller to clear the
backup without writing to the controller. Lost telemetry, unstable height or
interruption retain the backup. Cancellation drops any unsent target frame.
There are no automatic write or movement retries.

A preset-based target requires the same continuous height history. After a
manual preset recall, wait at least three seconds before requesting a target.
If height changes or a sample is late during preparation, the adapter cancels
the recall and restores any borrowed preset. It checks every accepted sample,
including changes that revert within one UART batch. A change during an
active keep-awake recall triggers a brake request.

After the release ACK, call `observe_released_height(now)` for each accepted
height frame. Continue forwarding directional changes to `observe_height(q)`
even before release. Early restoration can begin on a directional change.
Ending motion monitoring requires at least three seconds since recall and
1.5 seconds of unchanged raw Q after release. Gaps over 750 ms restart that
interval. The latest sample must also be at most 750 ms old. Call `tick()`
before clearing the journal so a height change during restoration keeps
monitoring active. Parameter replies alone cannot establish that motion ended.

The normal path of a target move and of a keep-awake cycle:

```mermaid
stateDiagram-v2
    [*] --> ScaleA: begin(tenths)
    [*] --> CurrentRaw: begin_keep_awake()
    ScaleA --> ScaleB: 0B = 24
    ScaleB --> Original: 0C = 39
    CurrentRaw --> Original: position 17 in range
    Original --> Backup: preset 3 read
    Backup --> Write: commit(true)
    Write --> Verify: 1A result 0
    Verify --> Recall: readback = target (target move)
    Verify --> CheckRaw: readback = target (keep-awake)
    CheckRaw --> Recall: position unchanged
    Recall --> Moving: recalled()
    Moving --> RestoreRead: target move, fresh, released, directional height change
    Moving --> RestoreRead: no early restore, 3 s since recall, 1.5 s stable after release, gaps ≤750 ms
    RestoreRead --> RestoreWrite: preset 3 = temporary
    RestoreRead --> ClearJournal: preset 3 = original
    RestoreWrite --> RestoreVerify: 1A result 0
    RestoreVerify --> ClearJournal: readback = original
    ClearJournal --> Monitoring: journal_cleared(true), move still under observation
    ClearJournal --> Idle: journal_cleared(true), other completion
    Monitoring --> Idle: 3 s since recall, 1.5 s stable after release, gaps ≤750 ms
    Preparing --> Idle: yield_keep_awake(), before commit
    Preparing --> Settle: yield_keep_awake(), after commit and before recall
    Settle --> RestoreRead: fresh, released, 2 s elapsed, 1.5 s stable
    Idle --> [*]
```

Failures and recovery. Before `commit(true)` nothing has been written, so a
failure returns to idle. After it, the transaction is _dirty_: a failure during
preparation or movement goes to `Settle` and then restores the original, while a
failure during restoration or inspection goes to `Fault` and keeps the backup.

```mermaid
stateDiagram-v2
    Preparing --> Idle: failure before commit (not dirty)
    Preparing --> Settle: failure after commit
    Moving --> Settle: cancel()
    Moving --> Settle: lost telemetry or 60 s timeout, brake requested
    Monitoring --> Idle: cancel, transport sends brake
    Monitoring --> Idle: lost telemetry or 60 s timeout, brake requested
    Settle --> RestoreRead: fresh, released, 2 s elapsed, 1.5 s stable
    RestoreRead --> Fault: third value or timeout
    RestoreWrite --> Fault: rejected or timeout
    RestoreVerify --> Fault: mismatch or timeout
    ClearJournal --> Fault: journal_cleared(false)
    [*] --> Fault: recover() at boot
    Fault --> Settle: retry_restore(), strict retry
    Fault --> RestoreCheck: restore_backup(), explicit Restore
    RestoreCheck --> RestoreConfirm: first read
    RestoreConfirm --> ClearJournal: second read, new sequence, same original
    RestoreConfirm --> RestoreWrite: second read, new sequence, same non-original
    RestoreCheck --> Fault: timeout or interrupted
    RestoreConfirm --> Fault: value changed, timeout or interrupted
    Fault --> RecoveryRead: check_recovery()
    RecoveryRead --> ClearJournal: preset 3 = original
    RecoveryRead --> Fault: any other value
    Fault --> AcceptRead: accept_current()
    AcceptRead --> AcceptVerify: first read
    AcceptVerify --> ClearJournal: second read, new sequence, same value
    AcceptVerify --> Fault: value changed
```

In `Monitoring` the transaction is busy with a verified original preset and
a retained backup. A Stop still goes through the transport's braking and
settling interlock. Lost telemetry or the 60 s movement timeout requests a
brake and ends monitoring with an error. A restoration failure while the move
is still being watched also requests one brake and preserves the backup.
Keep-awake waits for stable height before starting restoration. Stable height
alone cannot confirm that the desk reached its target.

`Preparing` groups the phases before the button is sent, from
`ScaleA`/`CurrentRaw` through `Backup`, `Write`, `Verify`, `CheckRaw` and `Recall`. Each phase that waits for a reply has a 700 ms timeout. Recovery
inspection also fails back to `Fault` if telemetry becomes stale, height is not
stable for 1.5 s, or a button release is outstanding.

`interrupted_by_change()` records whether this cycle encountered a caller-reported
height change or late sample (`abort_keep_awake()`) or a raw-position change
before recall. It stays true during cleanup, including if restoration later
fails. It therefore does not mean that the current error is recoverable: check
the subsequent error and restoration outcome separately. A timeout, mismatch or
rejection alone does not set this flag. `abort_keep_awake(now, brake)` requests a
brake only when the caller says so; the adapter passes whether the preset press
has been sent.

`yield_keep_awake()` cancels a healthy automatic cycle before recall without
marking it failed. A dirty preset goes through `Settle` and verified restoration;
an already-sent recall or restoration finishes normally. The adapter owns the
waiting user button and its cancellation deadline.

`PresetJournal` serializes a 64-byte little-endian record: an eight-byte header,
48-byte configured profile identity, original and temporary 16-bit raw values,
and CRC-32/ISO-HDLC over the first 60 bytes. The identity includes mapping and
control-policy revisions, mapping scalars, A/B, control ranges and directional
biases. It is compared byte for byte. The ESPHome v4 key derives from
`desk-preset-journal-v4:` plus the component ID; legacy versions use `v1:`.
A retained record is applied only to the matching profile. A resolved v4 record
means no backup remains only when the legacy key is missing or all zeros.
When v4 is missing or resolved, an active legacy record is imported under its
frozen historical profile and checked through normal recovery. Identical values
cannot prove that it predates Accept: an older component may have written a
newer backup after a downgrade.
A resolved marker also cannot override invalid or unreadable legacy storage.

Only explicit Accept clears legacy data, after saving the resolved v4 record.
It first checks that the legacy key is absent or readable at the expected size.
Both writes and their readbacks must succeed before Accept completes. A failure
keeps the in-memory original and blocks movement and recovery until a restart
rechecks the stored records. Startup and new borrowing never clear an active
legacy backup.

ESP32 storage checks distinguish an absent key from malformed or unreadable
storage, then verify saved bytes through NVS after sync. These checks cannot
recover data erased by ESPHome's own NVS initialization or a flash reset. Host
preferences support integration tests but do not provide power-loss durability.

The library has no storage backend. ESPHome owns journal persistence, UART,
buttons, publication and interlocks. See the adapter documentation for its
settling heuristic, autosave limitations and recovery workflow.

## T-key timer transaction

`desk_protocol/timer.h` adds `TimerSequence`, using only the existing selector 9
button frames. `begin(minutes, now)` accepts 30/60/90/120 and zero for cancel.
After a 5000 ms quiet interval it sends one to four 150 ms clicks, or five for
cancellation, with at least 1150 ms between press starts. It requires matching
press and release ACKs for each click. A final 5000 ms settling interval allows
the selection menu to commit. Call `poll_release()` before processing
RX, `accept()` for incoming frames, `tick()` with fresh/stable height, and drain
`take_frame()` immediately. The caller must serialize all other button/parameter
transactions. `cancel()` aborts the ESP sequence and can queue a release; it is
different from `begin(0, now)`, which requests cancellation of the desk timer.

Normal completion:

```mermaid
stateDiagram-v2
    [*] --> Quiet: begin(minutes) accepted
    Quiet --> Pressed: 5 s quiet, send press
    Pressed --> Acks: 150 ms, send release
    Acks --> Gap: both ACKs, clicks remaining
    Acks --> Settle: both ACKs, last click
    Gap --> Pressed: 1150 ms since last press
    Settle --> Idle: 5 s, completed = true
```

Failure and cancellation:

```mermaid
stateDiagram-v2
    state "Quiet / Pressed / Acks / Gap / Settle" as Active
    state "Abort remaining clicks" as Abort
    state release_pending <<choice>>
    Active --> Abort: failure or cancel
    Abort --> release_pending: cancel held pulse, queue release if needed
    release_pending --> Drain: release ACK pending
    release_pending --> Idle: no release ACK pending
    Drain --> Idle: release ACK received
    Acks --> Idle: release ACK timeout, latch release_fault
    Drain --> Idle: release ACK timeout, latch release_fault
```

`Active`, `Abort` and the choice node describe failure handling, not additional
enum phases. Failure clears `completed()`. A return to `Idle` after failure does
not mean that the requested timer was set or cancelled.

A failure is a height change, stale telemetry, an ACK timeout, a delayed
release, `cancel()`, or a gap of 2000 ms before the next press. It aborts the
remaining clicks without replay and queues a release if a press is held. The
sequence goes through `Drain` only while that release ACK is outstanding;
otherwise it returns to idle directly.

A release ACK timeout or a hold lasting at least 500 ms latches `release_fault()`
for the caller's remote-button interlock, even if the eventual release is
acknowledged. The fault remains set after returning to `Idle`, and `begin()`
rejects further timer requests on that instance.
`completed()` means the software sequence finished, not that the alarm state was
verified. No timer-state query, direct sound command or immediate cancel frame
is established for stock firmware. Physical local clicks remain invisible and
can invalidate the sequence. The ESP-driven timer sequence is experimental.
See [supported features and testing](validation.md).

## TB01 timer and buzzer transaction

`desk_protocol/custom_timer_buzzer.h` adds the opt-in TB01 protocol. ESPHome
probes only after verifying RS01 support and requires a matching TB01
capability response before a timer or buzzer request. The transaction matches
responses by operation and 16-bit nonce. The decoded `Frame` bodies
include the kind byte, without delimiters, escaping or checksum:

```text
Request: D7 01 op nonce_hi nonce_lo A_hi A_lo B_hi B_lo count
Reply:   D8 01 op nonce_hi nonce_lo result
```

`01` is the protocol version. The nonce, A and B are unsigned 16-bit big-endian
values. The reply echoes the request's operation and nonce.

| `op` | Operation        | A             | B              | `count`     |
| ---- | ---------------- | ------------- | -------------- | ----------- |
| `00` | Capability probe | 0             | 0              | 0           |
| `01` | Set timer        | Minutes       | 0              | 0           |
| `02` | Cancel timer     | 0             | 0              | 0           |
| `03` | Beep             | On time in ms | Off time in ms | Pulse count |

Results are `00` accepted, `01` invalid parameters, `02` busy and `03` backend
error. An accepted probe confirms the capability. A backend error leaves the
operation's outcome unknown. See [TB01 actions and limits](custom-timer-buzzer.md)
for argument ranges.

The 16-bit nonce cannot exclude every delayed response or undetected restart.

Stop and release requests immediately preempt a pending probe or write. Other
user commands and maintenance are refused while a TB01 write is pending.
Read-only capability probes yield to user commands and maintenance, which
retain their normal admission checks. Probe outcomes do not replace the last
user-command result.

Writes are not retried. A timeout or interruption leaves their outcome unknown.
An ACK is command acceptance, not physical feedback.

## Test fixtures

`tests/fixtures/manifest.json` records the provenance and SHA-256 of the UART RX
captures. Tests replay them across every possible two-chunk split, including
escaped values.
Synthetic cases cover malformed streams, maximum frames, unsigned time/sequence
wrap, stale data, ACK timeout and delayed release generation.

See [supported features and testing](validation.md) for completed hardware and host checks.

## Controller identity

`read_identity(selector, frame)` builds the four-byte request body
`11 selector 00 00` for verified text selectors 03, 04, 05, 06, 07 and 09.
`decode_identity(frame, value)` accepts `12 selector data sequence_be16`
with the selector's exact field width, printable ASCII and trailing NUL padding.
It returns a NUL-terminated string and the sequence number. It rejects counter
selector 08, unknown selectors, empty fields, embedded NULs followed by text,
non-ASCII values and wrong lengths. Output is unchanged when decoding fails.

| Selector | Data bytes | Observed content               |
| -------- | ---------: | ------------------------------ |
| 03       |         16 | `T150-22-03` and six NUL bytes |
| 04       |         17 | `LUMI LEGEND GROUP`            |
| 05       |          5 | `1.5.0`                        |
| 06       |          5 | `1.6` and two NUL bytes        |
| 07       |          8 | `1.9.0118`                     |
| 09       |          8 | `21/01/18`                     |

These replies identify the tested controller. `tests/identity_test.cpp` retains
the captured wire frames for XOR, sequence and escaping checks. The roles of
fields 05/06/07 and the date are unconfirmed; the adapter displays them without
assigning hardware, software or manufacturing-date meanings.

The ESPHome component requests only configured text entities, one request per
second while idle, at most three attempts per field per ESP32 boot. It accepts
a reply only for its current selector within 700 ms. Identity reads do not
block user controls, reset link freshness, acknowledge motion commands, write
presets or keep the controller awake.

## DT02 direct target extension

`direct_target.h` implements the optional ABI v1 D1 request/D2 response used
by explicit direct mode or automatic backend selection. Requests contain operation, nonce and
native preset coordinate S; replies have exactly 37 body bytes. Binding requires
build DT02, feature bitmap 3, A/B 24/39 and raw limits L=6/U=747. Feature bit 0
advertises direct targeting; bit 1 separately advertises the sleep-wrap fix.
GET reports guards even when motion is inhibited. Successful SET echoes S,
pre-commit current C and committed T, with post-commit mode 1/previous mode 0.
T is S+7 above C+4, S-6 below C-4, otherwise S, saturated to L/U. The host does
not precompensate S. Runtime advertisement does not attest installed flash.

`DirectTarget` uses one bounded GET/SET sequence, strict nonce/op/S correlation,
unsigned-clock deadlines and an explicit pending-brake event on uncertain SET.
The transport must not grant UART ownership elsewhere until that brake is
handled. It never creates preset writes, EEPROM saves, retries or a retarget
queue. A known stock image rejects D1 with EE/03; this is not a safe-opcode
reservation across unknown firmware revisions.

### Automatic target detection

`TargetDetection` matches the identity values in the table above and coefficients
24/39. It owns a read-only transaction: six exact identity reads,
coefficients 0B/0C, then a nonce-bound DT02 GET. Stock selection requires
two exact `EE 03 sequence_be16` replies, separated by a fresh model read.
The error has no nonce; the caller must hold exclusive UART command ownership.
Accepted sequences advance modulo 16 bits; an error may advance at most 32
from the latest accepted response or height sample. Replies expire after 800 ms.
Silence, unsupported identity, a malformed capability reply or conflicting
probe results leave the backend unknown. No movement or persistence command
is generated. The adapter cancels detection on other commands, waits at least
800 ms before restarting, and never carries a requested target across it.

## CL01 panel lock extension

CL01 adds panel locking to DT02. A DT02 capability reply alone does not establish
CL01 support. `panel_lock.h` validates the operation, version, build, nonce,
status, boolean fields and sequence against current telemetry. GET is read-only;
SET requires an idle controller and is never retried automatically.

Decoded request body: `D3 01 op nonce_hi nonce_lo`, with operations `00` GET,
`01` LOCK and `02` UNLOCK. Decoded replies contain fifteen bytes:

| Offset | Meaning                                                                 |
| ------ | ----------------------------------------------------------------------- |
| 0–1    | `D4 01`                                                                 |
| 2      | Requested operation                                                     |
| 3      | Status: `00` success, `01` bad request, `02` busy, `03` storage failure |
| 4      | Effective lock, 0 or 1                                                  |
| 5      | Physical release gate, 0 or 1                                           |
| 6      | Storage fault, 0 or 1                                                   |
| 7–10   | ASCII `CL01`                                                            |
| 11–12  | Echoed nonce, big-endian                                                |
| 13–14  | Controller sequence, big-endian                                         |

The usual framing, escaping and checksum apply. Invalid length/checksum or
insufficient TX queue space causes no mutation or reply. Invalid version or
operation returns bad-request status. The nonce correlates replies; it is not
authentication. [child_lock_protocol.py](../tools/child_lock_protocol.py) builds
requests and decodes captured replies offline without opening a device.

### Persistent lock record

EEPROM bytes `0x60/0x61` hold `A5 5A` for locked or `5A A5` for unlocked. Every
other pair boots locked with a storage fault. Stock save paths do not overwrite
these bytes. A changing SET locks RAM, invalidates the first byte, writes the
second, then commits the first, with repeated readback checks. A verified
same-state request avoids writes. GET reads cached runtime state, not EEPROM.

A failed write/readback leaves RAM locked, but may leave either durable state.
For example, invalidation may fail before an older unlocked record is changed,
or an unlock commit may succeed before verification fails. Storage-failure
status never proves a persistent lock. Only an explicit successful SET verifies
the requested record. Power loss before the first write can retain the old state.

The patch preserves the bootloader and hooks GPIO reading, boot initialization
and UART dispatch. It uses eight RAM bytes at `0x20000FC8` and a 2 KiB code
reservation at `0x08008C00`. The physical release gate checks one GPIO sample;
it is not a debounce guarantee. EEPROM I/O runs with saved/restored interrupt
masking. See [child_lock.S](../tools/patches/child_lock.S) for the exact write
sequence and [validation](validation.md) for completed checks.

### LK01 local panel operation

LK01 keeps the D3/D4 wire format and CL01 record. The panel combination changes
that same record; the next GET reports its state. Remote LOCK and UNLOCK remain
absolute operations rather than toggles.

Both local and remote changes require idle controls, an idle or paused RS01
state, inactive motor outputs and an available storage path. GET remains
read-only during a storage operation. A held local Stop blocks new native,
direct-target and reset/resume movement until all panel buttons are released,
even if a remote command unlocks the panel during the hold.

## RS01 reset and speed extension

RS01 includes DT02 and CL01. Its `D5` request body contains version 1,
operation, a 16-bit nonce, a 32-bit token and one argument byte; multibyte
integers are big-endian. Operations are GET=0, START=1, RESUME=2, RENEW=3,
CANCEL=4 and SPEED=5. SPEED accepts Normal=0 or Slow=1 in RAM only.

`D6` replies include the echoed operation/nonce, result, reset phase,
eligibility, next token, remaining lease, encoder speed, PWM and internal
position. A matching fresh reply is required before any dependent operation.
R7 advertises capability mask `0x1F`; bytes 46/47 carry START/RESUME admission
results (0 OK, 1 BAD, 2 STALE, 3 INELIGIBLE, 4 BUSY, 5 LOCKED, 6 GUARD).
Admission results must agree with the eligibility flags. They describe
admission after the request; byte 4 is the request's result. A successful START
or RESUME can therefore report BUSY in bytes 46/47 while the reset is active.
GET never starts or renews movement. CANCEL needs no token. Other mutations
consume a current token; an accepted renewal supplies the next one.

The controller lease lasts 1,500 nominal millisecond ticks. It is independent
of the full calibration duration. Expiry and cancellation clear remote hold,
cut output and leave explicit continuation to the user. The Slow cap is applied
after the stock speed-request limit and excludes reset and its return movement.
See [controls](reset-speed.md) and the source in `tools/patches/reset_speed.c`.

## TR01 motion trims

The four signed adjustments are Normal up, Normal down, Slow up and Slow down,
in that order. Each value is -3..+3 in controller units. See
[motion trims](motion-trims.md) for setup and use.

Requests have 17 decoded body bytes, including the kind and excluding XOR:

| Offset | Meaning                                           |
| ------ | ------------------------------------------------- |
| 0–2    | `D9 01 op`, with GET `00` or SET `01`             |
| 3–4    | Nonce, big-endian                                 |
| 5–8    | RS01 token, big-endian; zero for GET              |
| 9–12   | Expected active tuple, signed bytes; zero for GET |
| 13–16  | Desired tuple, signed bytes; zero for GET         |

Replies have 16 decoded body bytes:

| Offset | Meaning                                                                                  |
| ------ | ---------------------------------------------------------------------------------------- |
| 0–2    | `DA 01 03`, with the required capability value `03`                                      |
| 3      | Echoed operation                                                                         |
| 4      | Result: OK `00`, bad request `01`, stale `02`, busy `03`, guard `04`, storage error `05` |
| 5      | Storage: Default `00`, Verified `01`, Fault `02`, Uncertain `03`                         |
| 6      | Speed: Normal `00`, Slow `01`                                                            |
| 7      | Bit 0: persistent storage fault blocks desk controls; bit 1: platform-health fault       |
| 8–9    | Echoed nonce, big-endian                                                                 |
| 10–11  | Shared controller sequence, big-endian                                                   |
| 12–15  | Active RAM tuple, signed bytes                                                           |

SET requires an idle controller, a fresh RS01 token and matching expected values.
It accepts at most one changed trim, writes it and verifies the saved value.
GET and unchanged SET requests do not write EEPROM. Each invalid saved value
defaults to zero on startup without rewriting storage.

The returned values describe active RAM. Confirm an edit only from a matching
successful SET reply with Default or Verified storage and no fault flags.
Reject unknown fields and out-of-range values. Either fault flag prevents
editing; only bit 0 indicates that desk controls are blocked.

The response timeout is 2,000 ms. A lost reply or cancellation does not undo an
accepted write. Read the current state rather than retrying SET.

## Firmware maintenance

`prepare_current` prepares the catalog's current image, including an unchanged
reinstall when it is already installed. The status response supplies the target
name, target version, SHA-256 and preparation availability. Historical `patch*`
actions return HTTP 409; saved supported images still use the upload path.

The maintenance adapter accepts only these 55,296-byte application hashes:

| Image                            | SHA-256                                                            |
| -------------------------------- | ------------------------------------------------------------------ |
| Original                         | `bf52d596c81d6d499480a9dd3173e6991de5ee0c72364e0b53bc91ea89053faf` |
| DT02                             | `e5324473e0c7cdb43b0a3328d023454f56724875ab61973a5640c683727dabff` |
| CL01, including DT02             | `81933d93b8bc28ef0eb8b29bf7ae1c7b9104f0a8e03c1c2f8096d509de0f75d3` |
| RS01 R7, including DT02 and CL01 | `ad1f321c570de25abef0f106175a5722d709b92e5db6d3da792bed9cc55fe78b` |
| TB01                             | `eb4ea2ff574aab412d5b7c5b4d6a74a3515ab6329d5459fae2143baec2356f07` |
| FP01                             | `7ae194172863a9cff9847b671bfe24a1d33399d5fa3a90eabb158992f70a0adb` |
| TR01                             | `2493c4b1d24e1ed6b1e5fa478224a4466068d50b7d52781bc004e3b0d928dcc9` |
| BZ01                             | `e7b7392cb648209ca9b7eb0d5b02cd96f407bdfb73b2e5cfe5c5748398d13d25` |
| DS01                             | `3ecdedb88e63c6b83bb2b6816dbb8bb4003ead092f4430b405ba5706a4a6c5b9` |
| LK01                             | `040fa9a6de9b98124f90e9f631c26d3ec8860980a1c03f246b8f898e1b2aa6e1` |

The pinned loader erases 53 application pages, writes 25 blocks for original/DT02,
26 for CL01, 32 for RS01/TB01, or 53 for FP01 and later images. It leaves the final flash page untouched. Admission
requires an erased final page; verification covers the full 54 KiB application, including
unwritten bytes. Replacement headers contain our patch code, not vendor images.

Before installation, the ESP saves source/target block fingerprints. Interrupted
original-image recovery retains a third fingerprint set so it can be retried.
Every 1 KiB block must match a recorded identity or be erased, except at most one
partial block within the write payload. After the exact original is uploaded and
hashed, the adapter reconstructs a candidate for each image in the table and requires the
partial block to match a halfword-aligned programmed prefix followed by erased
bytes. This recovery path permits only original-image restoration. Multiple
partial blocks, programmed halfwords outside that pattern or a damaged final
page are rejected. Unknown images without the saved history are also rejected.

Image staging and verification reuse one RAM buffer. HTTP downloads retain shared
ownership through the synchronous send, even if the image is cleared concurrently.
See [maintenance instructions](firmware-update.md) for the user workflow and
[patch reproduction](validation.md#patch-reproduction) for build commands.

## Display settings

D7/D8 version 4 reads or sets the display mode and timeout as one pair.
`desk_protocol/display_settings.h` supplies the codec and confirmed-state client.
All multibyte values are big-endian; framing adds its usual checksum and escaping.

| Body              | Fields in order                                                          |
| ----------------- | ------------------------------------------------------------------------ |
| Request, 12 bytes | `D7 04`, operation, nonce u16, zero, mode, seconds u16, three zero bytes |
| Reply, 10 bytes   | `D8 04`, operation, nonce u16, result, capabilities, state, seconds u16  |

Operations are GET `0` and SET `1`. GET zeros the mode and timeout fields. SET uses
mode `0` for Auto blank or `1` for Normal, with a timeout of 1–65535 seconds.
Results are OK `0`, invalid `1` and busy `2`. Capabilities are `03`.
State bits are Auto `01`, attention `02`, time remaining `04`, last render blank
`08` and unavailable `10`. A rejected reply uses state `10` and a zero timeout.
Wrong lengths or versions receive no reply. GET and an unchanged SET do not
restart the display timer. Clients match the operation and nonce, and do not
retry an unacknowledged SET automatically.
