# CSS Zebra-Striped Table

Applies alternating row colors with `tr:nth-child(even)`, `tr:nth-child(odd)`, and a pink `tr:hover` highlight (`#EE1D65`).

## File

- [table_zebra_striping.html](./table_zebra_striping.html)

## Sample Output

```text
Bordered Table Dividers
Add the border-bottom property to th and td for horizontal dividers:

No | Student | Marks | Percemtage   [odd: #1D9BEE]
1  | Rs      | 100   | 99           [even: #f2f2f2]
2  | dp      | 100   | 100          [odd: #1D9BEE]
3  | dp      | 100   | 99           [even: #f2f2f2]
...
7  | Rs      | 100   | 99           [even: #f2f2f2]
(Hovering any row turns its background #EE1D65)
```
