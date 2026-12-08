# Slow Time Unbound: offsets for Skyrim 1.7.104

Every address, vtable slot and hardcoded class offset in plugin.cpp. The offsets count from the start of the function with that Address Library ID. The last column is blank to fill in.

## Call hooks

Each must land on a 5-byte call.

| Hook | 1.5.97 | 1.6.1170 | Source | 1.7.104 |
|---|---|---|---|---|
| NullGetCurrentMultiplier | `34175 + 0x6E` | `34968 + 0x6E` | [plugin.cpp:290](src/plugin.cpp#L290) | |
| NullMagicTimeSlowdownStop | `34177 + 0x35` | `34970 + 0x35` | [plugin.cpp:294](src/plugin.cpp#L294) | |
| SetMagicTimeSlowdownStart | `34175 + 0x5D` | `34968 + 0x5D` | [plugin.cpp:298](src/plugin.cpp#L298) | |
| GetActiveEffectMagnitude | `34175 + 0x4C` | `34968 + 0x4C` | [plugin.cpp:302](src/plugin.cpp#L302) | |
| BowZoomStartSGTM | `41779 + 0x5A` | `42860 + 0x5A` | [plugin.cpp:306](src/plugin.cpp#L306) | |
| BowZoomStopSGTM | `41780 + 0xBD` | `42861 + 0xC5` | [plugin.cpp:309](src/plugin.cpp#L309) | |

## Code patches

These overwrite instructions, so check the bytes and registers as well as the offset.

| Patch | 1.5.97 | 1.6.1170 | Source | 1.7.104 |
|---|---|---|---|---|
| NOP 19 bytes | `529316 + 0x0` | `34972 + 0x0` | [plugin.cpp:277](src/plugin.cpp#L277) |  |
| NOP 6 bytes | `41779 + 0x30` | `42860 + 0x30` | [plugin.cpp:281](src/plugin.cpp#L281) |  |
| NOP 2 bytes | `41780 + 0xAC` | `42861 + 0xB4` | [plugin.cpp:284](src/plugin.cpp#L284) |  |

## Virtual function hooks

Check that the slot number still means the same function.

| Hook | Class | Slot | Vtable | Source | 1.7.104 |
|---|---|---|---|---|---|
| PlayerCharacter_Update | PlayerCharacter | `0xAD` | 0 | [plugin.cpp:274](src/plugin.cpp#L274) | |
| SlowTimeStop | SlowTimeEffect | `0x13` | 0 | [plugin.cpp:286](src/plugin.cpp#L286) | |
