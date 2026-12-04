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
O L L K L K K
L K O O O K L
K J K # K O L
J O L O K L O
L O L O K K J
O K O L K O L
L L L K O L K
```

# Solution

```
O L L K L K K
L K O O O K L
K J K # K O L
J O L O K L O
L O L O K K J
O K O L K O L
L L L K O L K
```

## Move

Start: (4, 2), End: (4, 4), Sacrifice: (2, 6)

```
O L L K L K K
L K O O O K L
K J K # K O #
J O L O K L O
L O # # # K J
O K O L K O L
L L L K O L K
```

## Move

Start: (1, 5), End: (3, 5), Sacrifice: (0, 0)

```
# L L K L K K
L K O O O # L
K J K # K # #
J O L O K # O
L O # # # K J
O K O L K O L
L L L K O L K
```

## Move

Start: (5, 1), End: (5, 3), Sacrifice: (3, 0)

```
# L L K L K K
L K O O O # L
K J K # K # #
# O L O K # O
L O # # # K J
O # # # K O L
L L L K O L K
```

## Move

Start: (4, 0), End: (4, 5), Sacrifice: (4, 6)

```
# L L K L K K
L K O O O # L
K J K # K # #
# O L O K # O
# # # # # # #
O # # # K O L
L L L K O L K
```

## Move

Start: (0, 2), End: (2, 2), Sacrifice: (0, 3)

```
# L # # L K K
L K # O O # L
K J # # K # #
# O L O K # O
# # # # # # #
O # # # K O L
L L L K O L K
```

## Move

Start: (6, 3), End: (6, 5), Sacrifice: (2, 1)

```
# L # # L K K
L K # O O # L
K # # # K # #
# O L O K # O
# # # # # # #
O # # # K O L
L L L # # # K
```

## Move

Start: (0, 4), End: (2, 4), Sacrifice: (1, 3)

```
# L # # # K K
L K # # # # L
K # # # # # #
# O L O K # O
# # # # # # #
O # # # K O L
L L L # # # K
```

## Move

Start: (1, 1), End: (6, 1), Sacrifice: (1, 0)

```
# L # # # K K
# # # # # # L
K # # # # # #
# # L O K # O
# # # # # # #
O # # # K O L
L # L # # # K
```

## Move

Start: (5, 4), End: (5, 6), Sacrifice: (6, 2)

```
# L # # # K K
# # # # # # L
K # # # # # #
# # L O K # O
# # # # # # #
O # # # # # #
L # # # # # K
```

## Move

Start: (3, 2), End: (3, 4), Sacrifice: (0, 1)

```
# # # # # K K
# # # # # # L
K # # # # # #
# # # # # # O
# # # # # # #
O # # # # # #
L # # # # # K
```

## Move

Start: (1, 6), End: (6, 6), Sacrifice: (0, 6)

```
# # # # # K #
# # # # # # #
K # # # # # #
# # # # # # #
# # # # # # #
O # # # # # #
L # # # # # #
```

## Move

Start: (2, 0), End: (6, 0), Sacrifice: (0, 5)

```
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
```

