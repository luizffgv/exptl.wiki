# Description

This header provides utilities to deal with function objects, much like the Standard Library header `<functional>`.

# Classes

## `composable`

```cpp
template <typename Fn>
class composable;
```

Wraps around a callable object to provide function composition.

### Member functions

#### (constructor)

```cpp
composable(Fn fn);
```

Creates a `composable<Fn>` wrapping the callable `fn`.

#### `operator+`

```cpp
template <typename Fn2>
auto operator+(Fn2 rhs) const;
```

Given that `fn` is the currently wrapped callable, returns a `composable` that wraps around a callable which invokes `rhs(fn(args))` when called with the arguments `args`.

#### `operator()`

1. ```cpp
   template <typename... Args>
   decltype(auto) operator()(Args &&...args);
   ```

   Calls the wrapped function with arguments `args`.

2. ```cpp
   template <typename... Args>
   decltype(auto) operator()(Args &&...args) const;
   ```

   Same as **1**, but only allowed when the wrapped callable is equality preserving.