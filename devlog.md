# devlog

## 2026-12-20: v0.0.3 is Out with our store and Linux support

### Store and publishing

- `advc login` and `advc publish`: Games can now be published to the store;
- Store supports only free games for now. As we prepare all the legalities for selling and paying out creators.

### Linux port

- `advc` now compiles ON linux and FOR linux;
- Linux is significantly more complex than MacOs, so for now we only support X11 (XCB) and Pipewire.

### Internal improvements

- More robust saving file;
- Much better semantic checks when compiling.

### Language-visible changes:

  - $$ engine values, with $$none as the empty value;
  - Numbers do not convert: 0 is an integer, 0.0 a float and 1s a duration;
  - A concreteness rule: every type in code the game runs must be decided;
  - An unused ui parameter is an error.

### Improved UI engine

- More clear signals semantics;
- Each UI instance is cached and invalidated automatically when any of its captured values change.

## 2026-11-23: v0.0.2 Highlights

- Save files now survive new builds.

## New

### Save migration (advc save-migration <from> <to>)

`save-migration` generate an .advm file. These files allow the developer to specify how he wants the game save state to return, when the block the save file points to was deleted in the current version.

```advm
// main.advf
// func optWhat
//    func optWhat
//        crime::askedWhat = 1   // b0 = a0
//        wait sequence
//            talk AskWhat       // b1 = a1
//            talk OffWhat1      // b2 = a2
//  -         talk OffWhat2      // b3
//            talk What3         // b4 = a3
//        end                    // b5 = a4
//        crime::talking = 0     // b6 = a5
remap b3 to a3 // proposed
```

The remap row: `remap b3 to a3` means a save parked at old block b3 (the deleted OffWhat2 line) resumes at new block a3 (What3, the next surviving line).

### Voice and dialogue

- `say` is folded into the `talk` command.

## 2026-11-05: 0.0.1 - Hello

Hello,

We are new here. And we would like to introduce ourselves:

advc is a compiler for narrative games: point & click adventures, gamebooks,
visual novels. You write scenes, dialogue and UI in **ADVL**, our
indentation-based language, and `advc --release` hands you **one native
executable plus one packed asset file**.

Feel free to try us:

```
curl -fsSL https://github.com/advc-org/advc/raw/master/install.sh | sh
```
