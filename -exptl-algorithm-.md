# Description

This header provides general algorithms to make your life easier.

# Functions

## `flatten`

```cpp
template <typename T,
          typename T2 = T,
          std::input_iterator      In,
          std::output_iterator<T2> Out>
requires std::assignable_from<T2 &, T>
void flatten(In begin, In end, Out out)
```

Extracts elements from nested containers.

### Template parameters

- `T`: type of the elements to be extracted.
- `T2`: `value_type` of the output iterator
- `In`: type of the input iterators
- `Out`: type of the output iterator

### Parameters

- `begin`, `end`: range of elements to be extracted
- `out`: beginning of the destination range

### Example

```cpp
int v[][3][3]{{{0, 1, 2}, {3, 4, 5}, {6, 7, 8}},
              {{9, 10, 11}, {12, 13, 14}, {15, 16, 17}},
              {{18, 19, 20}, {21, 22, 23}, {24, 25, 26}}};

flatten<int>(
  std::cbegin(v), std::cend(v), ostream_iterator<int>(cout, " "));
```

output:

`0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 `

