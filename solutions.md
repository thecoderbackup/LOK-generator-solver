# Puzzle Solutions

## Game Description

Given a board, you must transform all symbols into #. To do this, find the word "LOK", which can be horizontal or vertical, and also backwards (i.e., "KOL" is also valid!). Every time you find a word, you must sacrifice a letter and transform it into # as well.

If there is a # in the middle of the word, you can ignore it, i.e., L#OK is also a valid word.

Your goal is to transform the entire board into #.

Remember that if you transform the entire board and have pending sacrifices, it means it is not a valid solution!

# Puzzle 1

## Generated Puzzle

```
K O O L # K K
L L K O L O O
J K L O L L J
O K K L O K L
K O J L K O L
O K O O L O J
L K L K O K K
```

## Solution

```
K O O L # K K
L L K O L O O
J K L O L L J
O K K L O K L
K O J L K O L
O K O O L O J
L K L K O K K
```

### Step 1

Start: (4, 3), End: (6, 3), Sacrifice: (4, 2)

```
K O O L # K K
L L K O L O O
J K L O L L J
O K K L O K L
K O # # K O L
O K O # L O J
L K L # O K K
```

### Step 2

Start: (3, 3), End: (3, 5), Sacrifice: (3, 1)

```
K O O L # K K
L L K O L O O
J K L O L L J
O # K # # # L
K O # # K O L
O K O # L O J
L K L # O K K
```

### Step 3

Start: (4, 0), End: (6, 0), Sacrifice: (0, 1)

```
K # O L # K K
L L K O L O O
J K L O L L J
O # K # # # L
# O # # K O L
# K O # L O J
# K L # O K K
```

### Step 4

Start: (4, 4), End: (4, 6), Sacrifice: (2, 2)

```
K # O L # K K
L L K O L O O
J K # O L L J
O # K # # # L
# O # # # # #
# K O # L O J
# K L # O K K
```

### Step 5

Start: (6, 2), End: (6, 5), Sacrifice: (6, 6)

```
K # O L # K K
L L K O L O O
J K # O L L J
O # K # # # L
# O # # # # #
# K O # L O J
# K # # # # #
```

### Step 6

Start: (0, 0), End: (0, 3), Sacrifice: (2, 6)

```
# # # # # K K
L L K O L O O
J K # O L L #
O # K # # # L
# O # # # # #
# K O # L O J
# K # # # # #
```

### Step 7

Start: (5, 1), End: (5, 4), Sacrifice: (2, 0)

```
# # # # # K K
L L K O L O O
# K # O L L #
O # K # # # L
# O # # # # #
# # # # # O J
# K # # # # #
```

### Step 8

Start: (0, 5), End: (2, 5), Sacrifice: (3, 0)

```
# # # # # # K
L L K O L # O
# K # O L # #
# # K # # # L
# O # # # # #
# # # # # O J
# K # # # # #
```

### Step 9

Start: (2, 1), End: (2, 4), Sacrifice: (3, 2)

```
# # # # # # K
L L K O L # O
# # # # # # #
# # # # # # L
# O # # # # #
# # # # # O J
# K # # # # #
```

### Step 10

Start: (1, 2), End: (1, 4), Sacrifice: (5, 5)

```
# # # # # # K
L L # # # # O
# # # # # # #
# # # # # # L
# O # # # # #
# # # # # # J
# K # # # # #
```

### Step 11

Start: (1, 1), End: (6, 1), Sacrifice: (5, 6)

```
# # # # # # K
L # # # # # O
# # # # # # #
# # # # # # L
# # # # # # #
# # # # # # #
# # # # # # #
```

### Step 12

Start: (0, 6), End: (3, 6), Sacrifice: (1, 0)

```
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
```

---

# Puzzle 2

## Generated Puzzle

```
L L K O K K L
L O O O J K O
J L L O K O K
K K L L O K #
O K J J K O L
L O O L O K J
K L K O L O J
```

## Solution

```
L L K O K K L
L O O O J K O
J L L O K O K
K K L L O K #
O K J J K O L
L O O L O K J
K L K O L O J
```

### Step 1

Start: (0, 2), End: (2, 2), Sacrifice: (6, 0)

```
L L # O K K L
L O # O J K O
J L # O K O K
K K L L O K #
O K J J K O L
L O O L O K J
# L K O L O J
```

### Step 2

Start: (3, 3), End: (3, 5), Sacrifice: (2, 0)

```
L L # O K K L
L O # O J K O
# L # O K O K
K K L # # # #
O K J J K O L
L O O L O K J
# L K O L O J
```

### Step 3

Start: (4, 4), End: (4, 6), Sacrifice: (5, 6)

```
L L # O K K L
L O # O J K O
# L # O K O K
K K L # # # #
O K J J # # #
L O O L O K #
# L K O L O J
```

### Step 4

Start: (6, 2), End: (6, 4), Sacrifice: (3, 2)

```
L L # O K K L
L O # O J K O
# L # O K O K
K K # # # # #
O K J J # # #
L O O L O K #
# L # # # O J
```

### Step 5

Start: (4, 1), End: (6, 1), Sacrifice: (5, 2)

```
L L # O K K L
L O # O J K O
# L # O K O K
K K # # # # #
O # J J # # #
L # # L O K #
# # # # # O J
```

### Step 6

Start: (2, 1), End: (2, 4), Sacrifice: (1, 4)

```
L L # O K K L
L O # O # K O
# # # # # O K
K K # # # # #
O # J J # # #
L # # L O K #
# # # # # O J
```

### Step 7

Start: (5, 3), End: (5, 5), Sacrifice: (4, 3)

```
L L # O K K L
L O # O # K O
# # # # # O K
K K # # # # #
O # J # # # #
L # # # # # #
# # # # # O J
```

### Step 8

Start: (0, 1), End: (3, 1), Sacrifice: (4, 2)

```
L # # O K K L
L # # O # K O
# # # # # O K
K # # # # # #
O # # # # # #
L # # # # # #
# # # # # O J
```

### Step 9

Start: (3, 0), End: (5, 0), Sacrifice: (2, 5)

```
L # # O K K L
L # # O # K O
# # # # # # K
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # O J
```

### Step 10

Start: (1, 0), End: (1, 5), Sacrifice: (6, 5)

```
L # # O K K L
# # # # # # O
# # # # # # K
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # J
```

### Step 11

Start: (0, 6), End: (2, 6), Sacrifice: (0, 5)

```
L # # O K # #
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # J
```

### Step 12

Start: (0, 0), End: (0, 4), Sacrifice: (6, 6)

```
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
```

---

# Puzzle 3

## Generated Puzzle

```
L L O L K
J L K O L
J O O K O
K O L L K
O L O K #
```

## Solution

```
L L O L K
J L K O L
J O O K O
K O L L K
O L O K #
```

### Step 1

Start: (0, 3), End: (2, 3), Sacrifice: (0, 1)

```
L # O # K
J L K # L
J O O # O
K O L L K
O L O K #
```

### Step 2

Start: (1, 4), End: (3, 4), Sacrifice: (1, 0)

```
L # O # K
# L K # #
J O O # #
K O L L #
O L O K #
```

### Step 3

Start: (1, 2), End: (3, 2), Sacrifice: (2, 1)

```
L # O # K
# L # # #
J # # # #
K O # L #
O L O K #
```

### Step 4

Start: (0, 0), End: (0, 4), Sacrifice: (2, 0)

```
# # # # #
# L # # #
# # # # #
K O # L #
O L O K #
```

### Step 5

Start: (4, 1), End: (4, 3), Sacrifice: (1, 1)

```
# # # # #
# # # # #
# # # # #
K O # L #
O # # # #
```

### Step 6

Start: (3, 0), End: (3, 3), Sacrifice: (4, 0)

```
# # # # #
# # # # #
# # # # #
# # # # #
# # # # #
```

---

# Puzzle 4

## Generated Puzzle

```
K O K O L # K
L L O O K K O
O O K O L O L
K K L K K O L
O O O J O L K
L O K K K K L
L K K L L O K
```

## Solution

```
K O K O L # K
L L O O K K O
O O K O L O L
K K L K K O L
O O O J O L K
L O K K K K L
L K K L L O K
```

### Step 1

Start: (5, 0), End: (5, 2), Sacrifice: (0, 1)

```
K # K O L # K
L L O O K K O
O O K O L O L
K K L K K O L
O O O J O L K
# # # K K K L
L K K L L O K
```

### Step 2

Start: (3, 4), End: (3, 6), Sacrifice: (4, 3)

```
K # K O L # K
L L O O K K O
O O K O L O L
K K L K # # #
O O O # O L K
# # # K K K L
L K K L L O K
```

### Step 3

Start: (2, 4), End: (5, 4), Sacrifice: (1, 2)

```
K # K O L # K
L L # O K K O
O O K O # O L
K K L K # # #
O O O # # L K
# # # K # K L
L K K L L O K
```

### Step 4

Start: (0, 2), End: (0, 4), Sacrifice: (6, 3)

```
K # # # # # K
L L # O K K O
O O K O # O L
K K L K # # #
O O O # # L K
# # # K # K L
L K K # L O K
```

### Step 5

Start: (1, 5), End: (4, 5), Sacrifice: (4, 6)

```
K # # # # # K
L L # O K # O
O O K O # # L
K K L K # # #
O O O # # # #
# # # K # K L
L K K # L O K
```

### Step 6

Start: (2, 2), End: (2, 6), Sacrifice: (2, 1)

```
K # # # # # K
L L # O K # O
O # # # # # #
K K L K # # #
O O O # # # #
# # # K # K L
L K K # L O K
```

### Step 7

Start: (6, 4), End: (6, 6), Sacrifice: (1, 4)

```
K # # # # # K
L L # O # # O
O # # # # # #
K K L K # # #
O O O # # # #
# # # K # K L
L K K # # # #
```

### Step 8

Start: (0, 6), End: (5, 6), Sacrifice: (3, 1)

```
K # # # # # #
L L # O # # #
O # # # # # #
K # L K # # #
O O O # # # #
# # # K # K #
L K K # # # #
```

### Step 9

Start: (3, 2), End: (6, 2), Sacrifice: (5, 3)

```
K # # # # # #
L L # O # # #
O # # # # # #
K # # K # # #
O O # # # # #
# # # # # K #
L K # # # # #
```

### Step 10

Start: (1, 0), End: (3, 0), Sacrifice: (3, 3)

```
K # # # # # #
# L # O # # #
# # # # # # #
# # # # # # #
O O # # # # #
# # # # # K #
L K # # # # #
```

### Step 11

Start: (0, 0), End: (6, 0), Sacrifice: (1, 3)

```
# # # # # # #
# L # # # # #
# # # # # # #
# # # # # # #
# O # # # # #
# # # # # K #
# K # # # # #
```

### Step 12

Start: (1, 1), End: (6, 1), Sacrifice: (5, 5)

```
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
```

---

# Puzzle 5

## Generated Puzzle

```
K L L J O L
O K O L L O
L O O J J O
L O K L O K
O K J O O L
K K K K O L
```

## Solution

```
K L L J O L
O K O L L O
L O O J J O
L O K L O K
O K J O O L
K K K K O L
```

### Step 1

Start: (3, 3), End: (5, 3), Sacrifice: (4, 2)

```
K L L J O L
O K O L L O
L O O J J O
L O K # O K
O K # # O L
K K K # O L
```

### Step 2

Start: (0, 0), End: (2, 0), Sacrifice: (0, 4)

```
# L L J # L
# K O L L O
# O O J J O
L O K # O K
O K # # O L
K K K # O L
```

### Step 3

Start: (4, 1), End: (4, 5), Sacrifice: (2, 4)

```
# L L J # L
# K O L L O
# O O J # O
L O K # O K
O # # # # #
K K K # O L
```

### Step 4

Start: (1, 1), End: (1, 3), Sacrifice: (2, 1)

```
# L L J # L
# # # # L O
# # O J # O
L O K # O K
O # # # # #
K K K # O L
```

### Step 5

Start: (0, 2), End: (3, 2), Sacrifice: (1, 5)

```
# L # J # L
# # # # L #
# # # J # O
L O # # O K
O # # # # #
K K K # O L
```

### Step 6

Start: (0, 1), End: (5, 1), Sacrifice: (1, 4)

```
# # # J # L
# # # # # #
# # # J # O
L # # # O K
O # # # # #
K # K # O L
```

### Step 7

Start: (0, 5), End: (3, 5), Sacrifice: (2, 3)

```
# # # J # #
# # # # # #
# # # # # #
L # # # O #
O # # # # #
K # K # O L
```

### Step 8

Start: (5, 2), End: (5, 5), Sacrifice: (0, 3)

```
# # # # # #
# # # # # #
# # # # # #
L # # # O #
O # # # # #
K # # # # #
```

### Step 9

Start: (3, 0), End: (5, 0), Sacrifice: (3, 4)

```
# # # # # #
# # # # # #
# # # # # #
# # # # # #
# # # # # #
# # # # # #
```

---

# Puzzle 6

## Generated Puzzle

```
L L # K L L K
K L O K O O O
K O L O K K L
J K L L O L K
K O O K L J O
O L K O O K K
K L L L O O K
```

## Solution

```
L L # K L L K
K L O K O O O
K O L O K K L
J K L L O L K
K O O K L J O
O L K O O K K
K L L L O O K
```

### Step 1

Start: (4, 3), End: (6, 3), Sacrifice: (3, 1)

```
L L # K L L K
K L O K O O O
K O L O K K L
J # L L O L K
K O O # L J O
O L K # O K K
K L L # O O K
```

### Step 2

Start: (1, 1), End: (1, 3), Sacrifice: (6, 2)

```
L L # K L L K
K # # # O O O
K O L O K K L
J # L L O L K
K O O # L J O
O L K # O K K
K L # # O O K
```

### Step 3

Start: (0, 3), End: (3, 3), Sacrifice: (1, 0)

```
L L # # L L K
# # # # O O O
K O L # K K L
J # L # O L K
K O O # L J O
O L K # O K K
K L # # O O K
```

### Step 4

Start: (0, 6), End: (2, 6), Sacrifice: (3, 0)

```
L L # # L L #
# # # # O O #
K O L # K K #
# # L # O L K
K O O # L J O
O L K # O K K
K L # # O O K
```

### Step 5

Start: (0, 5), End: (2, 5), Sacrifice: (4, 5)

```
L L # # L # #
# # # # O # #
K O L # K # #
# # L # O L K
K O O # L # O
O L K # O K K
K L # # O O K
```

### Step 6

Start: (3, 2), End: (5, 2), Sacrifice: (6, 5)

```
L L # # L # #
# # # # O # #
K O L # K # #
# # # # O L K
K O # # L # O
O L # # O K K
K L # # O # K
```

### Step 7

Start: (4, 0), End: (4, 4), Sacrifice: (3, 5)

```
L L # # L # #
# # # # O # #
K O L # K # #
# # # # O # K
# # # # # # O
O L # # O K K
K L # # O # K
```

### Step 8

Start: (5, 1), End: (5, 5), Sacrifice: (0, 1)

```
L # # # L # #
# # # # O # #
K O L # K # #
# # # # O # K
# # # # # # O
O # # # # # K
K L # # O # K
```

### Step 9

Start: (0, 4), End: (2, 4), Sacrifice: (4, 6)

```
L # # # # # #
# # # # # # #
K O L # # # #
# # # # O # K
# # # # # # #
O # # # # # K
K L # # O # K
```

### Step 10

Start: (6, 1), End: (6, 6), Sacrifice: (5, 6)

```
L # # # # # #
# # # # # # #
K O L # # # #
# # # # O # K
# # # # # # #
O # # # # # #
K # # # # # #
```

### Step 11

Start: (2, 0), End: (2, 2), Sacrifice: (3, 4)

```
L # # # # # #
# # # # # # #
# # # # # # #
# # # # # # K
# # # # # # #
O # # # # # #
K # # # # # #
```

### Step 12

Start: (0, 0), End: (6, 0), Sacrifice: (3, 6)

```
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
```

---

# Puzzle 7

## Generated Puzzle

```
K K L O K K
L L O K K O
K O J O O L
O K O L J O
L O L O K J
J L L O O K
```

## Solution

```
K K L O K K
L L O K K O
K O J O O L
O K O L J O
L O L O K J
J L L O O K
```

### Step 1

Start: (2, 0), End: (4, 0), Sacrifice: (5, 0)

```
K K L O K K
L L O K K O
# O J O O L
# K O L J O
# O L O K J
# L L O O K
```

### Step 2

Start: (1, 1), End: (3, 1), Sacrifice: (3, 4)

```
K K L O K K
L # O K K O
# # J O O L
# # O L # O
# O L O K J
# L L O O K
```

### Step 3

Start: (1, 3), End: (3, 3), Sacrifice: (0, 0)

```
# K L O K K
L # O # K O
# # J # O L
# # O # # O
# O L O K J
# L L O O K
```

### Step 4

Start: (4, 2), End: (4, 4), Sacrifice: (3, 5)

```
# K L O K K
L # O # K O
# # J # O L
# # O # # #
# O # # # J
# L L O O K
```

### Step 5

Start: (0, 2), End: (0, 4), Sacrifice: (2, 4)

```
# K # # # K
L # O # K O
# # J # # L
# # O # # #
# O # # # J
# L L O O K
```

### Step 6

Start: (1, 0), End: (1, 4), Sacrifice: (3, 2)

```
# K # # # K
# # # # # O
# # J # # L
# # # # # #
# O # # # J
# L L O O K
```

### Step 7

Start: (0, 1), End: (5, 1), Sacrifice: (5, 3)

```
# # # # # K
# # # # # O
# # J # # L
# # # # # #
# # # # # J
# # L # O K
```

### Step 8

Start: (0, 5), End: (2, 5), Sacrifice: (4, 5)

```
# # # # # #
# # # # # #
# # J # # #
# # # # # #
# # # # # #
# # L # O K
```

### Step 9

Start: (5, 2), End: (5, 5), Sacrifice: (2, 2)

```
# # # # # #
# # # # # #
# # # # # #
# # # # # #
# # # # # #
# # # # # #
```

---

# Puzzle 8

## Generated Puzzle

```
L L L O K
K O K K L
O L O O K
K O L O L
K # O O J
```

## Solution

```
L L L O K
K O K K L
O L O O K
K O L O L
K # O O J
```

### Step 1

Start: (1, 2), End: (3, 2), Sacrifice: (3, 3)

```
L L L O K
K O # K L
O L # O K
K O # # L
K # O O J
```

### Step 2

Start: (0, 2), End: (0, 4), Sacrifice: (1, 3)

```
L L # # #
K O # # L
O L # O K
K O # # L
K # O O J
```

### Step 3

Start: (1, 0), End: (1, 4), Sacrifice: (0, 1)

```
L # # # #
# # # # #
O L # O K
K O # # L
K # O O J
```

### Step 4

Start: (3, 0), End: (3, 4), Sacrifice: (4, 4)

```
L # # # #
# # # # #
O L # O K
# # # # #
K # O O #
```

### Step 5

Start: (2, 1), End: (2, 4), Sacrifice: (4, 2)

```
L # # # #
# # # # #
O # # # #
# # # # #
K # # O #
```

### Step 6

Start: (0, 0), End: (4, 0), Sacrifice: (4, 3)

```
# # # # #
# # # # #
# # # # #
# # # # #
# # # # #
```

---

# Puzzle 9

## Generated Puzzle

```
K K K L #
L O K O J
O K O K L
L O L K O
K L L O K
```

## Solution

```
K K K L #
L O K O J
O K O K L
L O L K O
K L L O K
```

### Step 1

Start: (1, 0), End: (1, 2), Sacrifice: (2, 1)

```
K K K L #
# # # O J
O # O K L
L O L K O
K L L O K
```

### Step 2

Start: (4, 2), End: (4, 4), Sacrifice: (4, 0)

```
K K K L #
# # # O J
O # O K L
L O L K O
# L # # #
```

### Step 3

Start: (0, 0), End: (3, 0), Sacrifice: (3, 4)

```
# K K L #
# # # O J
# # O K L
# O L K #
# L # # #
```

### Step 4

Start: (0, 2), End: (3, 2), Sacrifice: (3, 3)

```
# K # L #
# # # O J
# # # K L
# O # # #
# L # # #
```

### Step 5

Start: (0, 3), End: (2, 3), Sacrifice: (2, 4)

```
# K # # #
# # # # J
# # # # #
# O # # #
# L # # #
```

### Step 6

Start: (0, 1), End: (4, 1), Sacrifice: (1, 4)

```
# # # # #
# # # # #
# # # # #
# # # # #
# # # # #
```

---

# Puzzle 10

## Generated Puzzle

```
L O K J L L
K L L O L O
L O O O L K
L O K O O K
O K K O L L
L K O L K L
```

## Solution

```
L O K J L L
K L L O L O
L O O O L K
L O K O O K
O K K O L L
L K O L K L
```

### Step 1

Start: (5, 1), End: (5, 3), Sacrifice: (3, 1)

```
L O K J L L
K L L O L O
L O O O L K
L # K O O K
O K K O L L
L # # # K L
```

### Step 2

Start: (1, 1), End: (4, 1), Sacrifice: (1, 3)

```
L O K J L L
K # L # L O
L # O O L K
L # K O O K
O # K O L L
L # # # K L
```

### Step 3

Start: (0, 5), End: (2, 5), Sacrifice: (2, 0)

```
L O K J L #
K # L # L #
# # O O L #
L # K O O K
O # K O L L
L # # # K L
```

### Step 4

Start: (1, 2), End: (3, 2), Sacrifice: (4, 4)

```
L O K J L #
K # # # L #
# # # O L #
L # # O O K
O # K O # L
L # # # K L
```

### Step 5

Start: (2, 4), End: (5, 4), Sacrifice: (0, 3)

```
L O K # L #
K # # # L #
# # # O # #
L # # O # K
O # K O # L
L # # # # L
```

### Step 6

Start: (3, 0), End: (3, 5), Sacrifice: (5, 5)

```
L O K # L #
K # # # L #
# # # O # #
# # # # # #
O # K O # L
L # # # # #
```

### Step 7

Start: (0, 0), End: (0, 2), Sacrifice: (1, 4)

```
# # # # L #
K # # # # #
# # # O # #
# # # # # #
O # K O # L
L # # # # #
```

### Step 8

Start: (1, 0), End: (5, 0), Sacrifice: (2, 3)

```
# # # # L #
# # # # # #
# # # # # #
# # # # # #
# # K O # L
# # # # # #
```

### Step 9

Start: (4, 2), End: (4, 5), Sacrifice: (0, 4)

```
# # # # # #
# # # # # #
# # # # # #
# # # # # #
# # # # # #
# # # # # #
```

---

