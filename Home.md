# Basic usage
 1. [Structure of the library](#structure-of-the-library)
 2. A simple parser
 3. Transformations
 4. Recursion

## Structure of the library

The library lives in the `cppcmb` namespace. There are two main modules that you can use from there: `combinator_types` and `combinator_values`. The first one operates on types and allows you to write grammar with template syntax, the second one works with values and includes some operators for a more natural grammar notation. There is full interop between the two, you can even mix them (the values module is basically an instantiation wrapper of the types module).

Both modules require a template parameter that the combinators will operate on. That template parameter must be an [input iterator](https://en.cppreference.com/w/cpp/named_req/InputIterator), usually some kind of container's iterator (for example an `std::vector<token>::const_iterator`). It's a good idea to alias these modules with the desired input type before usage. From now on all examples will use the following setup:
```
using token_iterator = typename std::vector<token>::const_iterator;
using pt = cppcmb::combinator_types<token_iterator>;
using pv = cppcmb::combinator_values<token_iterator>;
```

### Result types
All combinators return with the type:
```
std::optional<std::pair<std::tuple<Elements...>, TokenIterator>>
```
If the optional if null, then the parser failed. If not, then the first element in the pair will be the tuple of all of the elements that have been parsed, and the second element is the iterator to the remaining output.

TODO: Write the remaining wiki...