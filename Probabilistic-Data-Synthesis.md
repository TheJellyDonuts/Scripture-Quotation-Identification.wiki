```
[
    line_number,
    {
         verse_1: v1_occurences,
         verse_2: v2_occurences,
         verse_3: v3_occurences,
         ...
    }
], ...
```
The line number correlates to the line number of the given clause. The structure following the line number is a dictionary containing every unique verse that any word in the clause was found in. 