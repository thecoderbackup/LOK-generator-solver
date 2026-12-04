# Puzzle Solutions

## Game Description

Given a board, you must transform all symbols into #. To do this, find the word "LOK", which can be horizontal or vertical, and also backwards (i.e., "KOL" is also valid!). Every time you find a word, you must sacrifice a letter and transform it into # as well.

If there is a # in the middle of the word, you can ignore it, i.e., L#OK is also a valid word.

Your goal is to transform the entire board into #.

Remember that if you transform the entire board and have pending sacrifices, it means it is not a valid solution!

# Puzzle 1

## Generated Puzzle

```
K L O O L J K
L O O K O L K
L K O K L O K
K J O L J J L
K # L O O K L
O K O K L O O
L O K O O L K
```

## Solution

```
K L O O L J K
L O O K O L K
L K O K L O K
K J O L J J L
K # L O O K L
O K O K L O O
L O K O O L K
```

### Step 1

Start: (1, 3), End: (1, 5), Sacrifice: (0, 2)

```
K L # O L J K
L O O # # # K
L K O K L O K
K J O L J J L
K # L O O K L
O K O K L O O
L O K O O L K
```

### Step 2

Start: (4, 6), End: (6, 6), Sacrifice: (4, 4)

```
K L # O L J K
L O O # # # K
L K O K L O K
K J O L J J L
K # L O # K #
O K O K L O #
L O K O O L #
```

### Step 3

Start: (4, 2), End: (4, 5), Sacrifice: (5, 5)

```
K L # O L J K
L O O # # # K
L K O K L O K
K J O L J J L
K # # # # # #
O K O K L # #
L O K O O L #
```

### Step 4

Start: (4, 0), End: (6, 0), Sacrifice: (3, 1)

```
K L # O L J K
L O O # # # K
L K O K L O K
K # O L J J L
# # # # # # #
# K O K L # #
# O K O O L #
```

### Step 5

Start: (3, 0), End: (3, 3), Sacrifice: (3, 6)

```
K L # O L J K
L O O # # # K
L K O K L O K
# # # # J J #
# # # # # # #
# K O K L # #
# O K O O L #
```

### Step 6

Start: (0, 1), End: (2, 1), Sacrifice: (0, 5)

```
K # # O L # K
L # O # # # K
L # O K L O K
# # # # J J #
# # # # # # #
# K O K L # #
# O K O O L #
```

### Step 7

Start: (2, 4), End: (2, 6), Sacrifice: (6, 4)

```
K # # O L # K
L # O # # # K
L # O K # # #
# # # # J J #
# # # # # # #
# K O K L # #
# O K O # L #
```

### Step 8

Start: (0, 0), End: (0, 4), Sacrifice: (5, 3)

```
# # # # # # K
L # O # # # K
L # O K # # #
# # # # J J #
# # # # # # #
# K O # L # #
# O K O # L #
```

### Step 9

Start: (5, 1), End: (5, 4), Sacrifice: (0, 6)

```
# # # # # # #
L # O # # # K
L # O K # # #
# # # # J J #
# # # # # # #
# # # # # # #
# O K O # L #
```

### Step 10

Start: (1, 0), End: (1, 6), Sacrifice: (6, 1)

```
# # # # # # #
# # # # # # #
L # O K # # #
# # # # J J #
# # # # # # #
# # # # # # #
# # K O # L #
```

### Step 11

Start: (6, 2), End: (6, 5), Sacrifice: (3, 5)

```
# # # # # # #
# # # # # # #
L # O K # # #
# # # # J # #
# # # # # # #
# # # # # # #
# # # # # # #
```

### Step 12

Start: (2, 0), End: (2, 3), Sacrifice: (3, 4)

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
L J K O L
L O K K L
O K O L J
K K O O L
# K O L O
```

## Solution

```
L J K O L
L O K K L
O K O L J
K K O O L
# K O L O
```

### Step 1

Start: (2, 1), End: (2, 3), Sacrifice: (4, 4)

```
L J K O L
L O K K L
O # # # J
K K O O L
# K O L #
```

### Step 2

Start: (1, 3), End: (4, 3), Sacrifice: (0, 1)

```
L # K O L
L O K # L
O # # # J
K K O # L
# K O # #
```

### Step 3

Start: (1, 0), End: (1, 2), Sacrifice: (2, 4)

```
L # K O L
# # # # L
O # # # #
K K O # L
# K O # #
```

### Step 4

Start: (0, 0), End: (3, 0), Sacrifice: (4, 2)

```
# # K O L
# # # # L
# # # # #
# K O # L
# K # # #
```

### Step 5

Start: (0, 2), End: (0, 4), Sacrifice: (4, 1)

```
# # # # #
# # # # L
# # # # #
# K O # L
# # # # #
```

### Step 6

Start: (3, 1), End: (3, 4), Sacrifice: (1, 4)

```
# # # # #
# # # # #
# # # # #
# # # # #
# # # # #
```

---

# Puzzle 3

## Generated Puzzle

```
K L O K K
O O J # O
L K O K L
K O L L K
L L O K K
```

## Solution

```
K L O K K
O O J # O
L K O K L
K O L L K
L L O K K
```

### Step 1

Start: (0, 1), End: (2, 1), Sacrifice: (3, 2)

```
K # O K K
O # J # O
L # O K L
K O # L K
L L O K K
```

### Step 2

Start: (0, 4), End: (2, 4), Sacrifice: (3, 4)

```
K # O K #
O # J # #
L # O K #
K O # L #
L L O K K
```

### Step 3

Start: (2, 0), End: (2, 3), Sacrifice: (4, 3)

```
K # O K #
O # J # #
# # # # #
K O # L #
L L O # K
```

### Step 4

Start: (4, 1), End: (4, 4), Sacrifice: (0, 3)

```
K # O # #
O # J # #
# # # # #
K O # L #
L # # # #
```

### Step 5

Start: (3, 0), End: (3, 3), Sacrifice: (0, 2)

```
K # # # #
O # J # #
# # # # #
# # # # #
L # # # #
```

### Step 6

Start: (0, 0), End: (4, 0), Sacrifice: (1, 2)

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
J L L L O K
K L O K O L
K O L O L L
O O O J O O
L K K L O K
O K O L K O
```

## Solution

```
J L L L O K
K L O K O L
K O L O L L
O O O J O O
L K K L O K
O K O L K O
```

### Step 1

Start: (2, 0), End: (4, 0), Sacrifice: (3, 1)

```
J L L L O K
K L O K O L
# O L O L L
# # O J O O
# K K L O K
O K O L K O
```

### Step 2

Start: (2, 2), End: (4, 2), Sacrifice: (0, 3)

```
J L L # O K
K L O K O L
# O # O L L
# # # J O O
# K # L O K
O K O L K O
```

### Step 3

Start: (5, 1), End: (5, 3), Sacrifice: (0, 0)

```
# L L # O K
K L O K O L
# O # O L L
# # # J O O
# K # L O K
O # # # K O
```

### Step 4

Start: (1, 1), End: (1, 3), Sacrifice: (5, 0)

```
# L L # O K
K # # # O L
# O # O L L
# # # J O O
# K # L O K
# # # # K O
```

### Step 5

Start: (4, 3), End: (4, 5), Sacrifice: (3, 3)

```
# L L # O K
K # # # O L
# O # O L L
# # # # O O
# K # # # #
# # # # K O
```

### Step 6

Start: (2, 4), End: (5, 4), Sacrifice: (3, 5)

```
# L L # O K
K # # # O L
# O # O # L
# # # # # #
# K # # # #
# # # # # O
```

### Step 7

Start: (1, 0), End: (1, 5), Sacrifice: (2, 3)

```
# L L # O K
# # # # # #
# O # # # L
# # # # # #
# K # # # #
# # # # # O
```

### Step 8

Start: (0, 2), End: (0, 5), Sacrifice: (5, 5)

```
# L # # # #
# # # # # #
# O # # # L
# # # # # #
# K # # # #
# # # # # #
```

### Step 9

Start: (0, 1), End: (4, 1), Sacrifice: (2, 5)

```
# # # # # #
# # # # # #
# # # # # #
# # # # # #
# # # # # #
# # # # # #
```

---

# Puzzle 5

## Generated Puzzle

```
L J K O L L
O J L O K L
K L J J K L
K O K K J O
O K O O O J
L J L L L K
```

## Solution

```
L J K O L L
O J L O K L
K L J J K L
K O K K J O
O K O O O J
L J L L L K
```

### Step 1

Start: (1, 2), End: (1, 4), Sacrifice: (4, 5)

```
L J K O L L
O J # # # L
K L J J K L
K O K K J O
O K O O O #
L J L L L K
```

### Step 2

Start: (3, 2), End: (5, 2), Sacrifice: (2, 3)

```
L J K O L L
O J # # # L
K L J # K L
K O # K J O
O K # O O #
L J # L L K
```

### Step 3

Start: (3, 0), End: (5, 0), Sacrifice: (2, 2)

```
L J K O L L
O J # # # L
K L # # K L
# O # K J O
# K # O O #
# J # L L K
```

### Step 4

Start: (2, 1), End: (4, 1), Sacrifice: (2, 5)

```
L J K O L L
O J # # # L
K # # # K #
# # # K J O
# # # O O #
# J # L L K
```

### Step 5

Start: (0, 2), End: (0, 4), Sacrifice: (5, 1)

```
L J # # # L
O J # # # L
K # # # K #
# # # K J O
# # # O O #
# # # L L K
```

### Step 6

Start: (3, 3), End: (5, 3), Sacrifice: (1, 5)

```
L J # # # L
O J # # # #
K # # # K #
# # # # J O
# # # # O #
# # # # L K
```

### Step 7

Start: (0, 5), End: (5, 5), Sacrifice: (3, 4)

```
L J # # # #
O J # # # #
K # # # K #
# # # # # #
# # # # O #
# # # # L #
```

### Step 8

Start: (0, 0), End: (2, 0), Sacrifice: (0, 1)

```
# # # # # #
# J # # # #
# # # # K #
# # # # # #
# # # # O #
# # # # L #
```

### Step 9

Start: (2, 4), End: (5, 4), Sacrifice: (1, 1)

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
K K K K O L
O O L O K K
L L O L O O
J K L O O L
K J L K K O
K O L K J L
```

## Solution

```
K K K K O L
O O L O K K
L L O L O O
J K L O O L
K J L K K O
K O L K J L
```

### Step 1

Start: (1, 2), End: (1, 4), Sacrifice: (4, 0)

```
K K K K O L
O O # # # K
L L O L O O
J K L O O L
# J L K K O
K O L K J L
```

### Step 2

Start: (0, 0), End: (2, 0), Sacrifice: (2, 5)

```
# K K K O L
# O # # # K
# L O L O #
J K L O O L
# J L K K O
K O L K J L
```

### Step 3

Start: (0, 2), End: (3, 2), Sacrifice: (2, 4)

```
# K # K O L
# O # # # K
# L # L # #
J K # O O L
# J L K K O
K O L K J L
```

### Step 4

Start: (0, 1), End: (2, 1), Sacrifice: (3, 0)

```
# # # K O L
# # # # # K
# # # L # #
# K # O O L
# J L K K O
K O L K J L
```

### Step 5

Start: (5, 0), End: (5, 2), Sacrifice: (4, 4)

```
# # # K O L
# # # # # K
# # # L # #
# K # O O L
# J L K # O
# # # K J L
```

### Step 6

Start: (2, 3), End: (4, 3), Sacrifice: (4, 1)

```
# # # K O L
# # # # # K
# # # # # #
# K # # O L
# # L # # O
# # # K J L
```

### Step 7

Start: (3, 1), End: (3, 5), Sacrifice: (5, 4)

```
# # # K O L
# # # # # K
# # # # # #
# # # # # #
# # L # # O
# # # K # L
```

### Step 8

Start: (0, 3), End: (0, 5), Sacrifice: (5, 3)

```
# # # # # #
# # # # # K
# # # # # #
# # # # # #
# # L # # O
# # # # # L
```

### Step 9

Start: (1, 5), End: (5, 5), Sacrifice: (4, 2)

```
# # # # # #
# # # # # #
# # # # # #
# # # # # #
# # # # # #
# # # # # #
```

---

# Puzzle 7

## Generated Puzzle

```
L J O K O
J J L K L
# L O O K
K O L O K
L O K L K
```

## Solution

```
L J O K O
J J L K L
# L O O K
K O L O K
L O K L K
```

### Step 1

Start: (3, 0), End: (3, 2), Sacrifice: (0, 1)

```
L # O K O
J J L K L
# L O O K
# # # O K
L O K L K
```

### Step 2

Start: (1, 2), End: (4, 2), Sacrifice: (1, 0)

```
L # O K O
# J # K L
# L # O K
# # # O K
L O # L K
```

### Step 3

Start: (2, 1), End: (2, 4), Sacrifice: (1, 4)

```
L # O K O
# J # K #
# # # # #
# # # O K
L O # L K
```

### Step 4

Start: (0, 0), End: (0, 3), Sacrifice: (0, 4)

```
# # # # #
# J # K #
# # # # #
# # # O K
L O # L K
```

### Step 5

Start: (1, 3), End: (4, 3), Sacrifice: (1, 1)

```
# # # # #
# # # # #
# # # # #
# # # # K
L O # # K
```

### Step 6

Start: (4, 0), End: (4, 4), Sacrifice: (3, 4)

```
# # # # #
# # # # #
# # # # #
# # # # #
# # # # #
```

---

# Puzzle 8

## Generated Puzzle

```
K O L O J
L O K J K
K L O K K
O O L O L
L K # L L
```

## Solution

```
K O L O J
L O K J K
K L O K K
O O L O L
L K # L L
```

### Step 1

Start: (1, 2), End: (3, 2), Sacrifice: (3, 4)

```
K O L O J
L O # J K
K L # K K
O O # O #
L K # L L
```

### Step 2

Start: (2, 0), End: (4, 0), Sacrifice: (0, 3)

```
K O L # J
L O # J K
# L # K K
# O # O #
# K # L L
```

### Step 3

Start: (2, 3), End: (4, 3), Sacrifice: (1, 3)

```
K O L # J
L O # # K
# L # # K
# O # # #
# K # # L
```

### Step 4

Start: (0, 0), End: (0, 2), Sacrifice: (4, 4)

```
# # # # J
L O # # K
# L # # K
# O # # #
# K # # #
```

### Step 5

Start: (2, 1), End: (4, 1), Sacrifice: (0, 4)

```
# # # # #
L O # # K
# # # # K
# # # # #
# # # # #
```

### Step 6

Start: (1, 0), End: (1, 4), Sacrifice: (2, 4)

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
K O L K O L
O K K O L K
L O K O L L
O K L O O L
K L O K L O
L L K O K L
```

## Solution

```
K O L K O L
O K K O L K
L O K O L L
O K L O O L
K L O K L O
L L K O K L
```

### Step 1

Start: (2, 0), End: (4, 0), Sacrifice: (3, 3)

```
K O L K O L
O K K O L K
# O K O L L
# K L # O L
# L O K L O
L L K O K L
```

### Step 2

Start: (0, 3), End: (0, 5), Sacrifice: (4, 4)

```
K O L # # #
O K K O L K
# O K O L L
# K L # O L
# L O K # O
L L K O K L
```

### Step 3

Start: (3, 2), End: (5, 2), Sacrifice: (2, 4)

```
K O L # # #
O K K O L K
# O K O # L
# K # # O L
# L # K # O
L L # O K L
```

### Step 4

Start: (3, 1), End: (3, 5), Sacrifice: (1, 0)

```
K O L # # #
# K K O L K
# O K O # L
# # # # # #
# L # K # O
L L # O K L
```

### Step 5

Start: (5, 1), End: (5, 4), Sacrifice: (4, 3)

```
K O L # # #
# K K O L K
# O K O # L
# # # # # #
# L # # # O
L # # # # L
```

### Step 6

Start: (2, 2), End: (2, 5), Sacrifice: (4, 1)

```
K O L # # #
# K K O L K
# O # # # #
# # # # # #
# # # # # O
L # # # # L
```

### Step 7

Start: (1, 5), End: (5, 5), Sacrifice: (1, 2)

```
K O L # # #
# K # O L #
# O # # # #
# # # # # #
# # # # # #
L # # # # #
```

### Step 8

Start: (0, 0), End: (0, 2), Sacrifice: (2, 1)

```
# # # # # #
# K # O L #
# # # # # #
# # # # # #
# # # # # #
L # # # # #
```

### Step 9

Start: (1, 1), End: (1, 4), Sacrifice: (5, 0)

```
# # # # # #
# # # # # #
# # # # # #
# # # # # #
# # # # # #
# # # # # #
```

---

# Puzzle 10

## Generated Puzzle

```
L O K O # L K
K L L O K L O
O O L O K O L
L K J O L K J
O K L O L O L
L J L O K J O
K J K O L K K
```

## Solution

```
L O K O # L K
K L L O K L O
O O L O K O L
L K J O L K J
O K L O L O L
L J L O K J O
K J K O L K K
```

### Step 1

Start: (1, 5), End: (3, 5), Sacrifice: (3, 0)

```
L O K O # L K
K L L O K # O
O O L O K # L
# K J O L # J
O K L O L O L
L J L O K J O
K J K O L K K
```

### Step 2

Start: (0, 0), End: (0, 2), Sacrifice: (5, 5)

```
# # # O # L K
K L L O K # O
O O L O K # L
# K J O L # J
O K L O L O L
L J L O K # O
K J K O L K K
```

### Step 3

Start: (0, 6), End: (2, 6), Sacrifice: (4, 2)

```
# # # O # L #
K L L O K # #
O O L O K # #
# K J O L # J
O K # O L O L
L J L O K # O
K J K O L K K
```

### Step 4

Start: (2, 2), End: (2, 4), Sacrifice: (1, 1)

```
# # # O # L #
K # L O K # #
O O # # # # #
# K J O L # J
O K # O L O L
L J L O K # O
K J K O L K K
```

### Step 5

Start: (4, 1), End: (4, 4), Sacrifice: (5, 1)

```
# # # O # L #
K # L O K # #
O O # # # # #
# K J O L # J
O # # # # O L
L # L O K # O
K J K O L K K
```

### Step 6

Start: (4, 6), End: (6, 6), Sacrifice: (4, 0)

```
# # # O # L #
K # L O K # #
O O # # # # #
# K J O L # J
# # # # # O #
L # L O K # #
K J K O L K #
```

### Step 7

Start: (0, 5), End: (6, 5), Sacrifice: (3, 2)

```
# # # O # # #
K # L O K # #
O O # # # # #
# K # O L # J
# # # # # # #
L # L O K # #
K J K O L # #
```

### Step 8

Start: (1, 2), End: (1, 4), Sacrifice: (6, 0)

```
# # # O # # #
K # # # # # #
O O # # # # #
# K # O L # J
# # # # # # #
L # L O K # #
# J K O L # #
```

### Step 9

Start: (5, 2), End: (5, 4), Sacrifice: (0, 3)

```
# # # # # # #
K # # # # # #
O O # # # # #
# K # O L # J
# # # # # # #
L # # # # # #
# J K O L # #
```

### Step 10

Start: (3, 1), End: (3, 4), Sacrifice: (6, 1)

```
# # # # # # #
K # # # # # #
O O # # # # #
# # # # # # J
# # # # # # #
L # # # # # #
# # K O L # #
```

### Step 11

Start: (1, 0), End: (5, 0), Sacrifice: (3, 6)

```
# # # # # # #
# # # # # # #
# O # # # # #
# # # # # # #
# # # # # # #
# # # # # # #
# # K O L # #
```

### Step 12

Start: (6, 2), End: (6, 4), Sacrifice: (2, 1)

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

