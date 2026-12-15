# LOK Based Puzzle Generator

This puzzle generator is inspired by the puzzle book "LOK" created by Blaž Urban Gracar under Letibus Design, and its digital adaptation "LOK Digital" developed by Icedrop Games in collaboration with Raindrinker and published by Draknek & Friends.

In the original LOK, players engage in mind-bending word-search puzzles where the goal is to find keywords with special effects to black out all cells in a grid. The digital version expands this with procedural puzzles and new mechanics.

References:
- Original LOK puzzle book: [Blaž Urban Gracar's site](https://www.blazgracar.com/lok) and [Itch.io](https://letibus.itch.io/lok)
- LOK Digital: [Official site](https://lok-digital.com/), [Steam](https://store.steampowered.com/app/2207440/LOK_Digital/), [Google Play](https://play.google.com/store/apps/details?id=com.IcedropGames.LOK), [App Store](https://apps.apple.com/us/app/lok-digital/id6476513210)

## Game Description

Given a board, you must transform all symbols into #. To do this, find the word "LOK", which can be horizontal or vertical, and also backwards (i.e., "KOL" is also valid!). Every time you find a word, you must sacrifice a letter and transform it into # as well.

If there is a # in the middle of the word, you can ignore it, i.e., L#OK is also a valid word.

Your goal is to transform the entire board into #.

Remember that if you transform the entire board and have pending sacrifices, it means it is not a valid solution!

# Generated Puzzle

```
J L K O L # K
K O K O L L O
L O J K J K L
K O J L J O L
K O J K L O O
L O J K L L K
L O L K L O K
```

# Solution

```
J L K O L # K
K O K O L L O
L O J K J K L
K O J L J O L
K O J K L O O
L O J K L L K
L O L K L O K
```

## Move

Start: (0, 2), End: (0, 4), Sacrifice: (4, 2)

```
J L # # # # K
K O K O L L O
L O J K J K L
K O J L J O L
K O # K L O O
L O J K L L K
L O L K L O K
```

## Move

Start: (3, 6), End: (5, 6), Sacrifice: (2, 2)

```
J L # # # # K
K O K O L L O
L O # K J K L
K O J L J O #
K O # K L O #
L O J K L L #
L O L K L O K
```

## Move

Start: (0, 6), End: (2, 6), Sacrifice: (4, 5)

```
J L # # # # #
K O K O L L #
L O # K J K #
K O J L J O #
K O # K L # #
L O J K L L #
L O L K L O K
```

## Move

Start: (2, 0), End: (2, 3), Sacrifice: (3, 2)

```
J L # # # # #
K O K O L L #
# # # # J K #
K O # L J O #
K O # K L # #
L O J K L L #
L O L K L O K
```

## Move

Start: (6, 4), End: (6, 6), Sacrifice: (3, 4)

```
J L # # # # #
K O K O L L #
# # # # J K #
K O # L # O #
K O # K L # #
L O J K L L #
L O L K # # #
```

## Move

Start: (3, 0), End: (3, 3), Sacrifice: (4, 3)

```
J L # # # # #
K O K O L L #
# # # # J K #
# # # # # O #
K O # # L # #
L O J K L L #
L O L K # # #
```

## Move

Start: (2, 5), End: (5, 5), Sacrifice: (5, 2)

```
J L # # # # #
K O K O L L #
# # # # J # #
# # # # # # #
K O # # L # #
L O # K L # #
L O L K # # #
```

## Move

Start: (5, 0), End: (5, 3), Sacrifice: (6, 2)

```
J L # # # # #
K O K O L L #
# # # # J # #
# # # # # # #
K O # # L # #
# # # # L # #
L O # K # # #
```

## Move

Start: (1, 2), End: (1, 4), Sacrifice: (0, 1)

```
J # # # # # #
K O # # # L #
# # # # J # #
# # # # # # #
K O # # L # #
# # # # L # #
L O # K # # #
```

## Move

Start: (1, 0), End: (1, 5), Sacrifice: (5, 4)

```
J # # # # # #
# # # # # # #
# # # # J # #
# # # # # # #
K O # # L # #
# # # # # # #
L O # K # # #
```

## Move

Start: (4, 0), End: (4, 4), Sacrifice: (0, 0)

```
# # # # # # #
# # # # # # #
# # # # J # #
# # # # # # #
# # # # # # #
# # # # # # #
L O # K # # #
```

## Move

Start: (6, 0), End: (6, 3), Sacrifice: (2, 4)

```
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
```

