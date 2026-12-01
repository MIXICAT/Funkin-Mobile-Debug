# Character Animation Events (V-Slice)

These reusable custom song events are written for V-Slice's Polymod HScript system.

## Files

- `PlayCharacterAnimationEvent.hxc`
- `StopEventAnimationEvent.hxc`

Copy both files into your mod:

```
YourMod/
└── scripts/
    └── events/
        ├── PlayCharacterAnimationEvent.hxc
        └── StopEventAnimationEvent.hxc
```

Restart/reload the mod so V-Slice registers the scripted events.

## Play Character Animation

| Field | Meaning |
|---|---|
| Character Name | Character ID to display/play, such as `pico` |
| Target | Player or Opponent slot |
| Animation Name | Animation defined by that character |
| Duration | Seconds to keep the event active. `0` uses natural animation completion |
| Hold Last Frame | If a non-looped animation ends before a positive duration, keep its final frame visible |
| Looped | Loop the animation until the duration ends, or indefinitely when duration is `0` |
| Force Restart | Restart the animation even if it is already playing |
| Ignore Other Animations | Ask the character to ignore most other animation requests while this animation plays |

### Duration rules

- `Duration = 0`, `Looped = false`: play once, then restore the original character (or return the same character to idle).
- `Duration = 0`, `Looped = true`: loop indefinitely until Stop Event Animation or another Play Character Animation event replaces it.
- Positive duration: the event ends when the duration expires.
- Positive duration + non-looped + Hold Last Frame: the animation freezes on its last frame until the duration expires.
- Positive duration + looped: the animation loops until the duration expires.

## Stop Event Animation

Select Player or Opponent. It immediately ends the active event animation on that slot and restores the original character if a temporary character swap occurred.

## Replacement behavior

There is only one active event animation per slot. A new Play Character Animation event on the same slot interrupts the previous one. The original character saved at the start of the event sequence is preserved across replacements, so a chain such as BF -> Pico -> Senpai restores BF rather than accidentally restoring Pico.

If the requested character is already in the selected slot, no character swap occurs; the animation is played directly on that character.

Player and Opponent slots are independent.

## Compatibility notes

These scripts use V-Slice APIs found in the Funkin Debug repository's current source:
- `ScriptedSongEvent` / `SongEventSchema`
- `PlayState.instance.currentStage`
- `Stage.getBoyfriend()`, `Stage.getDad()`, and their `pop` forms
- `Stage.addCharacter()`
- `CharacterDataParser.fetchCharacter()`
- `BaseCharacter.playAnimation()`

They do not modify engine source files. They are intended to be copied into any compatible V-Slice mod. They have not yet been run through an in-game test, so verify the behavior in a test chart before using them in a release.
