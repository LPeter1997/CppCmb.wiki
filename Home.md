# Basic usage
 1. [Structure of the library](#structure-of-the-library)
 2. [A simple parser](#a-simple-parser)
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

## A simple parser

We will assume that we have the following `token` type:
```
struct token {
    enum type {
        number, left_paren, right_paren,
        plus, minus, star, slash, hat,
        epsilon
    };
    type ty;
    std::string lexeme;
};
```
It's a general setup we can work with. We will also need a source of tokens, we'll assume we have a `lex` function that produces a vector of these tokens from a C-style string:
```
std::vector<token> lex(char const* src);
```
**Note: it is very important to have your token list terminated with a token that can only appear at the end of file to avoid out-of-bounds errors. Usually the token type `epsilon` or `end_of_file` is used for this.**

### A baby parser
The simplest parser we can make is one that reads a token and accepts it anyway:
```
auto tokens = lex("+12");
// Template-style
auto result1 = pt::one()(std::cbegin(tokens));
// Value-style
auto result2 = pv::one(std::cbegin(tokens));

if (result1 && result2) {
	std::puts("Success!");
		
	auto& data1 = result1->first;
	auto& data2 = result2->first;

	// Use the data for something
}
else {
	std::puts("Fail!");
}
```
The combinator `one` returns the current element in the input, it always succeeds. Both style of combinators do the exact same thing, the only difference is that the template-style one had to be instantiated before usage (hence the extra parentheses). There will be more significant differences along the way.

### Matching a token

TODO: Write the remaining wiki...