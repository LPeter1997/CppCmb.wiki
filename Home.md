# Basic usage
 1. [Structure of the library](#structure-of-the-library)
 2. [A simple parser](#a-simple-parser)
 3. The combinators
 4. Transformations
 5. Recursion

## Structure of the library

The library lives in the `cppcmb` namespace. There are two main modules that you can use from there: `combinator_types` and `combinator_values`. The first one operates on types and allows you to write grammar with template syntax, the second one works with values and includes some operators for a more natural grammar notation. There is full interop between the two, you can even mix them (the values module is basically an instantiation wrapper of the types module).

Both modules require a template parameter that the combinators will operate on. That template parameter must be an [input iterator](https://en.cppreference.com/w/cpp/named_req/InputIterator), usually some kind of container's iterator (for example an `std::vector<token>::const_iterator`). It's a good idea to alias these modules with the desired input type before usage. From now on all examples will use the following setup:
```c++
using token_iterator = typename std::vector<token>::const_iterator;
using pt = cppcmb::combinator_types<token_iterator>;
using pv = cppcmb::combinator_values<token_iterator>;
```

### Result types
All combinators return with the type:
```c++
std::optional<std::pair<std::tuple<Elements...>, TokenIterator>>
```
If the optional if null, then the parser failed. If not, then the first element in the pair will be the tuple of all of the elements that have been parsed, and the second element is the iterator to the remaining output.

## A simple parser

We will assume that we have the following `token` type:
```c++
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
```c++
std::vector<token> lex(char const* src);
```
**Note: it is very important to have your token list terminated with a token that can only appear at the end of file to avoid out-of-bounds errors. Usually the token type `epsilon` or `end_of_file` is used for this.**

### A baby parser
The simplest parser we can make is one that reads a token and accepts it anyway:
```c++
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
A common thing you want to do (almost all operations on terminals) when parsing is matching the current token with something (like a token type). As this library aims to be generic, it doesn't have the concept of tokens or token types. Because of this, the terminal matching functionality has to be implemented by the library user (the library could help somehow, advices are welcome). The match implementation in our situation:
```c++
template <token::type Expected_Type>
constexpr pv::result_type<token> match_combinator(token_iterator it) {
	auto result = pv::one(it);
	if (result) {
		if (std::get<0>(result->first).ty == Expected_Type) {
			return result;
		}
	}
	return std::nullopt;
}
```
The `result_type` is an alias for the return type, you just list the things the combinator returns. It can be found both in the template-style and the value-style module.

Before we can use this as a combinator, we have to wrap it:
```c++
// Template-style
template <token::type Expected_Type>
using term_t = pt::wrap<match_combinator<Expected_Type>>;

// Value-style
template <token::type Expected_Type>
static constexpr auto term_v = pv::wrap<match_combinator<Expected_Type>>;
```
**Note: In the examples things are shown both the template-style and the value-style way. You don't have to do that, just stick to the one you prefer, or mix them as you feel like.**

Now if we want to accept only a plus symbol at the beginning, we can use:
```c++
// Template-style
auto result1 = term_t<token::add>()(std::cbegin(tokens));
// Value-style
auto result2 = term_v<token::add>(std::cbegin(tokens));

if (result1 && result2) {
	std::puts("Success!");
}
else {
	std::puts("Fail!");
}
```

### Sequencing tokens
Most of the times you'll want tokens and combinators to match in a sequence and retrieve all of the matched values. Sequencing can be done with the `seq` combinator. For example, we want to recognize numbers with a plus sign before them:
```c++
// Template-style
auto result1 = pt::seq<term_t<token::add>, term_t<token::num>>()(std::cbegin(tokens));
// Value-style
auto result2 = pv::seq(term_v<token::add>, term_v<token::num>)(std::cbegin(tokens));

if (result1 && result2) {
	std::puts("Success!");
	auto& data1 = result1->first;
	auto& data2 = result1->first;
}
else {
	std::puts("Fail!");
}
```
This will only succeed when there is a plus sign followed by a number. On success, `data1` and `data2` will contain a tuple of two tokens.

TODO: Write the remaining wiki...