# Puzzle 1

One Elf has the important job of loading all of the rucksacks with supplies for the jungle journey. Unfortunately, that Elf didn't quite follow the packing instructions, and so a few items now need to be rearranged.

Each rucksack has two large compartments. All items of a given type are meant to go into exactly one of the two compartments. The Elf that did the packing failed to follow this rule for exactly one item type per rucksack.

The Elves have made a list of all of the items currently in each rucksack (your puzzle input), but they need your help finding the errors. Every item type is identified by a single lowercase or uppercase letter (that is, a and A refer to different types of items).

The list of items for each rucksack is given as characters all on a single line. A given rucksack always has the same number of items in each of its two compartments, so the first half of the characters represent items in the first compartment, while the second half of the characters represent items in the second compartment.

For example, suppose you have the following list of contents from six rucksacks:

``` txt
vJrwpWtwJgWrhcsFMMfFFhFp
jqHRNqRjqzjGDLGLrsFMfFZSrLrFZsSL
PmmdzqPrVvPwwTWBwg
wMqvLMZHhHMvwLHjbvcjnnSBnvTQFn
ttgJtRGJQctTZtZT
CrZsJsPPZsGzwwsLwLmpwMDw
```

- The first rucksack contains the items `vJrwpWtwJgWrhcsFMMfFFhFp`, which means its first compartment contains the items `vJrwpWtwJgWr`, while the second compartment contains the items `hcsFMMfFFhFp`. The only item type that appears in both compartments is lowercase p.
- The second rucksack's compartments contain `jqHRNqRjqzjGDLGL` and `rsFMfFZSrLrFZsSL`. The only item type that appears in both compartments is uppercase L.
- The third rucksack's compartments contain `PmmdzqPrV` and `vPwwTWBwg`; the only common item type is uppercase P.
- The fourth rucksack's compartments only share item type v.
- The fifth rucksack's compartments only share item type t.
- The sixth rucksack's compartments only share item type s.

To help prioritize item rearrangement, every item type can be converted to a priority:

- Lowercase item types a through z have priorities 1 through 26.
- Uppercase item types A through Z have priorities 27 through 52.

In the above example, the priority of the item type that appears in both compartments of each rucksack is 16 (p), 38 (L), 42 (P), 22 (v), 20 (t), and 19 (s); the sum of these is 157.

Find the item type that appears in both compartments of each rucksack. **What is the sum of the priorities of those item types?**

***

# Puzzle 2

As you finish identifying the misplaced items, the Elves come to you with another issue.

For safety, the Elves are divided into groups of three. Every Elf carries a badge that identifies their group. For efficiency, within each group of three Elves, the badge is the only item type carried by all three Elves. That is, if a group's badge is item type B, then all three Elves will have item type B somewhere in their rucksack, and at most two of the Elves will be carrying any other item type.

The problem is that someone forgot to put this year's updated authenticity sticker on the badges. All of the badges need to be pulled out of the rucksacks so the new authenticity stickers can be attached.

Additionally, nobody wrote down which item type corresponds to each group's badges. The only way to tell which item type is the right one is by finding the one item type that is common between all three Elves in each group.

Every set of three lines in your list corresponds to a single group, but each group can have a different badge item type. So, in the above example, the first group's rucksacks are the first three lines:

``` txt
vJrwpWtwJgWrhcsFMMfFFhFp
jqHRNqRjqzjGDLGLrsFMfFZSrLrFZsSL
PmmdzqPrVvPwwTWBwg
```

And the second group's rucksacks are the next three lines:

``` txt
wMqvLMZHhHMvwLHjbvcjnnSBnvTQFn
ttgJtRGJQctTZtZT
CrZsJsPPZsGzwwsLwLmpwMDw
```

In the first group, the only item type that appears in all three rucksacks is lowercase r; this must be their badges. In the second group, their badge item type must be Z.

Priorities for these items must still be found to organize the sticker attachment efforts: here, they are 18 (r) for the first group and 52 (Z) for the second group. The sum of these is 70.

Find the item type that corresponds to the badges of each three-Elf group. **What is the sum of the priorities of those item types?**

***

# Implementation

The input file `input.txt` is read into a vector of strings named `sacks` that is used for the remainder of the program.

## Puzzle 1

For every string in the vector `sacks`, split it into two equal-length substrings. Then for each character in the first substring check for that character in the second substring. If that character is found in the second substring then we have found the common item. Calculate the priority of that item and add it to the running sum then move on to the next string.

## Puzzle 2

For this puzzle, I made two implementations to try to speed up the execution time. Both operate on the same principles but use different data types to implement them.

### Implementation 1

For every group of 3 strings in the vector `sacks` I created 2 sets to store each character in the first two strings, one set for the first string, another for the second string. Then for every character in the third string, check if that character appears in **_both_** sets, if it does then it is the desired character for this group of strings. Calculate the priority of that item and add it to the running sum and move to the next group.

### Implementation 2

This implementation relies on the same principle as implementation 1 but does not use the set class to implement it. Rather, for the first two strings in each group, create a new string that will contain all the characters in the given string once. For example, the string `aabbCcccdDfff` will be converted into the string `abCcdDf`. After this is done for the first 2 strings in the group of 3, the rest of the implementation is the same as above.

### Implementation differences

Both implementations calculate the same value but implementation 2 runs significantly faster. Originally I was running this in the CLion IDE and the execution time for implementation 1 was above 2 ms while the execution time for implementation 2 is around 0.15-0.2 ms, yielding an almost 10x improvement. However, when running the program directly from the terminal, implementation 1 runs in about 0.88 ms while implementation 2 still runs in about 0.15-0.2 ms. 

Another potential way to improve the runtime of implementation 1 would be to use an unordered set instead of an ordered set but this has not been tested.
