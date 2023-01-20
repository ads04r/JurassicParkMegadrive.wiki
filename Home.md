This is a Python library for encoding a custom state password for the Megadrive game Jurassic Park. A description to the encoding of the passwords follows.

Passwords are 8 characters. Each character is 5 bits, total password is 40 bits.

Character 1 (bits 1-5) is the level (0, 2, 4, 6, 8, A, C for Grant, G, I, K, M, O for raptor.) Character 8 (bits 36-40) is a checksum (all previous characters summed, divided by 32, the checksum is the remainder.) All other characters are slightly offset, because we're using 5-bit digits (0-9, A-V) to represent seven 4-bit values, one for the ammo of each weapon.

Each ammo value can be 0-60, however, the game rounds to the nearest multiple of 4, so only 4 bits per weapon required. 7 weapons need 28 bits, which is 6 characters, with a remainder of 2 bits. These 2 final bits are the skill level, 0 for easy, 1 for medium and 2 for hard.

The number of lives is not stored.

| Bits  | Purpose                  |
|-------|--------------------------|
| 1-5   | Level (of game)          |
| 6-9   | Blue Darts (0-15)        |
| 10-13 | Red Darts (0-15)         |
| 14-17 | Stun gun ammo (0-15)     |
| 18-21 | Bombs (0-15)             |
| 22-25 | Blue Jerry Cans (0-15)   |
| 26-29 | Rockets (0-15)           |
| 30-33 | Red Jerry Cans (0-15)    |
| 34-35 | Skill level (0-2)        |
| 36-40 | Checksum                 |

The raptor is much simpler, most of the code doesn't matter provided the checksum is correct. Character 1 is the level, character 7 is the skill, 1 for easy, 2 for medium, 3 for hard. The other five characters can be anything, eg PENIS

`GOATSE1Q`
`ISMELL1T`
`KNOB111H`
`MUNTER1I`
`ORGASM10`
