# Basic usage
 1. [Structure of the library](#structure-of-the-library)
 2. [A simple parser](#a-simple-parser)
 3. [The combinators](#the-combinators)
 4. [Transformations](#transformations)
 5. [Advanced parser and recursion](#advanced-parser-and-recursion)

## Structure of the library

The library lives in the `cppcmb` namespace. There are two main modules that you can use from there: `combinator_types` and `combinator_values`. The first one operates on types and allows you to write grammar with template syntax, the second one works with values and includes some operators for a more natural grammar notation. There is full interop between the two, you can even mix them (the values module is basically an instantiation wrapper of the types module).

Both modules require a template parameter that the combinators will operate on. That template parameter must be a [forward iterator](https://en.cppreference.com/w/cpp/named_req/ForwardIterator), usually some kind of container's iterator (for example an `std::vector<token>::const_iterator`). It's a good idea to alias these modules with the desired input type before usage. From now on all examples will use the following setup:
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
**Note: If the tuple has a single element, it's automatically unwrapped for you.**

If the optional if null, then the parser failed. If not, then the first element in the pair will be the tuple of all of the elements that have been parsed, and the second element is the iterator to the remaining output.

## A simple parser

We will assume that we have the following `token` type:
```c++
struct token {
    enum type {
        num, lparen, rparen,
        add, sub, mul, div, expon, // +, -, *, /, ^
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
A common thing you want to do (almost all operations on terminals) when parsing is matching the current token with something (like a token type). As this library aims to be generic, it doesn't have the concept of tokens or token types. Because of this, the terminal matching functionality has to be implemented by the library user. The match implementation in our situation:
```c++
template <token::type Expected_Type>
constexpr pv::result_type<token> match_combinator(token_iterator it) {
	auto result = pv::one(it);
	if (result) {
		if (result->first.ty == Expected_Type) {
			return result;
		}
	}
	return std::nullopt;
}
```
**Note: Later, when [transformations](#transformations) are discussed, there will be a [more elegant implementation](#transformations-that-can-fail) of this functionality.**

The `result_type` is an alias for the return type, you just list the things the combinator returns. It can be found both in the template-style and the value-style module.

Before we can use this as a combinator, we have to wrap it:
```c++
// Template-style
template <token::type Expected_Type>
using term_t = pt::cmb<match_combinator<Expected_Type>>;

// Value-style
template <token::type Expected_Type>
static constexpr auto term_v = pv::cmb<match_combinator<Expected_Type>>;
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
	auto& data2 = result2->first;
}
else {
	std::puts("Fail!");
}
```
This will only succeed when there is a plus sign followed by a number. On success, `data1` and `data2` will contain a tuple of two tokens.

Sequencing is such a common operation, that it got it's own `operator&`, so the above can be rewritten as:
```c++
// Template-style
auto result1 = (term_t<token::add>() & term_t<token::num>())(std::cbegin(tokens));
// Value-style
auto result2 = (term_v<token::add> & term_v<token::num>)(std::cbegin(tokens));
```
As you can see, template-style parsers need to be instantiated to be used with the operators.

Also, it's worth mentioning that most of the time you should factor out your parser:
```c++
// Template-style
auto parser1 = term_t<token::add>() & term_t<token::num>();
auto result1 = parser1(std::cbegin(tokens));
// Value-style
auto parser2 = term_v<token::add> & term_v<token::num>;
auto result2 = parser2(std::cbegin(tokens));
```
_From now on, the execution in the examples will be omitted._

### Alternatives
It's common that the grammar has alternatives for a given rule. Let's say, we want to parse a number that is preceded either by a plus, or a minus sign. This is where the `alt` combinator comes into the picture:
```c++
// Template-style
auto parser1 = pt::seq<
	pt::alt<term_t<token::add>, term_t<token::sub>>,
	term_t<token::num>
>();
// Value-style
auto parser2 = pv::seq(
	pv::alt(term_v<token::add>, term_v<token::sub>),
	term_v<token::num>
);
```
**Note: All alternatives must result in the same type. If one results in one token, the others must too. The return type is deduced from the first option in the alternatives. If you wish to have different structures in the alternatives, look into the [transformations](#transformations) chapter.**

This parser only recognizes numbers prefixed with `+` or `-`. Alternatives are as common as sequences, so there is an `operator|` for them. We can rewrite the whole thing like this (only showing the value-style):
```c++
auto parser2 = (term_v<token::add> | term_v<token::sub>) & term_v<token::num>;
```
**Note: Using the operator syntax is equivalent to the function/template syntax. You can even mix them.**

## The combinators

Here is a complete list of all of the combinators and their usage:

* `succ`: Always succeeds, does not advance the position. Returns an empty tuple as a result.
* `fail`: Always fails. Data type needs to be provided. For example, if we want to parse two `int`s, but we fail, we can do so by:
```c++
return pv::fail<std::tuple<int, int>>(it);
```
* `one`: Returns the current token and advances the position. Always succeeds.
* `opt`: Makes a combinator optional. The resulting data will be wrapped into an `std::optional`. Always succeeds. For example, if we want an optional `+` or `-` before a number:
```c++
auto parser = pv::opt(term_v<token::add> | term_v<token::sub>) & term_v<token::num>;
```
`opt` also has it's own operator, the `operator~`. Rewriting the previous example:
```c++
auto parser = ~(term_v<token::add> | term_v<token::sub>) & term_v<token::num>;
```
* `seq`: Sequences combinators, applying one after another. Only succeeds if all of the elements succeed. The results are concatenated into a single tuple. Has an alternate `operator&` for nicer syntax.
* `alt`: Tries to apply all of the provided combinators until one of them succeeds. The succeeding one is returned. If none succeeds, it fails. It's required to have all the cases return the same type of value. If multiple can succeed, the first one will be returned. Has an alternate `operator|` for nicer syntax.
* `rep`: Repeatedly applies a combinator while it succeeds. Collects the results into a container. Always succeeds. For example, if we want to accept any number of `+` symbols before a number:
```c++
auto parser = pv::rep<std::vector>(term_v<token::add>) & term_v<token::num>;
```
* `rep1`: Same as `rep`, but only accepts the result if it matched at least once, fails otherwise.

## Transformations
Sometimes we need to normalize our resulting values (building an AST for example). We can apply transformations to successful combinator results using the `map` function. It requires a combinator and a function that transforms the data if it was successful. For example, we can turn number tokens into actual integers:
```c++
// The converter function
int token_to_int(token const& t) {
	return std::stoi(t.val);
}

// The parser itself
auto parser = pv::map(term_v<token::num>, pv::fn<token_to_int>);
```
Note, that we have to wrap our mapping function into an `fn`.

Here the parser will have a return type `result_type<int>` instead of `result_type<token>`.

Here is a more complex example, where we can have an optional sign before the number and we want to convert it to the resulting value:
```c++
// Mapper
int to_int(std::optional<token> const& sign, token const& num) {
	int value =  std::stoi(num.val);
	if (sign) {
		if (sign->ty == token::sub) {
			value = -value;
		}
	}
	return value;
}

// Parser
auto parser = pv::map(pv::opt(term_v<token::add> | term_v<token::sub>) & term_v<token::num>, pv::fn<to_int>);
```

Mapping also has it's unique operator to make it less verbose, the `operator[]`. The previous example rewritten:
```c++
auto parser = (pv::opt(term_v<token::add> | term_v<token::sub>) & term_v<token::num>)[pv::fn<to_int>];
```
Note, that `opt` also has it's own operator, so this can be further rewritten to:
```c++
auto parser = (~(term_v<token::add> | term_v<token::sub>) & term_v<token::num>)[pv::fn<to_int>];
```

### Transformations that can fail
Sometimes the parser needs to fail at a transformation, and we need to be able to express that the transformation failed, and so should the parser. There is a type in both the template-style and value-style modules called `maybe<T>`, which is basically an optional with the exact same operations (they are not compatible however!) If the mapping function returns with this type, it can signal the failure of the transformation by returning a null option. With this, we can implement the single token matching functionality a lot nicer:
```c++
// A transformation that could fail
template <token::type Expected_Type>
constexpr pv::maybe<token> match_mapper(token const& tok) {
	if (tok.ty == Expected_Type) {
		return tok;
	}
	return std::nullopt;
}

// Template-style
template <token::type Expected_Type>
using term_t = pt::map<pt::one, pt::fn<match_mapper<Expected_Type>>>;

// Value-style
template <token::type Expected_Type>
static constexpr auto term_v = pv::one[pv::fn<match_mapper<Expected_Type>>];
```
If we use the library-provided `filter` transformation, we can implement it even nicer with a predicate:
```c++
// Token matching predicate
template <token::type Expected_Type>
constexpr bool match_predicate(token const& tok) {
	return tok.ty == Expected_Type;
}

// Template-style
template <token::type Expected_Type>
using term_t = pt::map<pt::one, pt::filter<pt::fn<match_predicate<Expected_Type>>>>;

// Value-style
template <token::type Expected_Type>
static constexpr auto term_v = pv::one[pv::filter(pv::fn<match_predicate<Expected_Type>>)];
```

### Transformations provided by the library
To make things easier, the library provides some common transformation functions:
* `filter`: Succeeds or fails based on a predicate.
* `select`: Selects elements from the result. For example, if you want a number between parenthesis but only care about the number itself, you can do it like so:
```c++
auto parser = (term_v<token::lparen> & term_v<token::num> & term_v<token::rparen>)[pv::select<1>];
```
You can select multiple elements too. If you want to select only the parenthesis in the previous example:
```c++
auto parser = (term_v<token::lparen> & term_v<token::num> & term_v<token::rparen>)[pv::select<0, 2>];
```
* `foldl`: Applies folding from left to a result type of `(initial value, list)`.
* `foldr`: Applies folding from right to a result type of `(list, initial value)`.

## Advanced parser and recursion

Now that you know all of the tools the library provides, we'll build an example mathematical expression parser with the following EBNF grammar:
```
expression ::= addition
addition ::= multiplication { ('+' | '-') multiplication }
multiplication ::= exponentiation { ('+' | '-') exponentiation }
exponentiation ::= { atomic '^' } atomic
atomic ::= NUMBER | '(' expression ')'
```
This is a complex-enough grammar to show the capabilities of the library: it contains recursion, left and right-associative operators.

First, we will define an AST:
```c++
struct expr_t {
	virtual double eval() const = 0;
};

struct num_expr_t : public expr_t {
	int val;

	explicit num_expr_t(token const& tok)
		: val(std::stoi(tok.val)) {
	}

	virtual double eval() const override {
		return double(val);
	}
};

struct bin_expr_t : public expr_t {
	token::type op;
	expr_t* left;
	expr_t* right;

	explicit bin_expr_t(token::type op, expr_t* l, expr_t* r)
		: op(op), left(l), right(r) {
	}

	virtual double eval() const override {
		auto l = left->eval();
		auto r = right->eval();

		switch (op) {
		case token::add: return l + r;
		case token::sub: return l - r;
		case token::mul: return l * r;
		case token::div: return l / r;
		case token::expon: return std::pow(l, r);

		default: assert(false);
		}
		return 0.0;
	}
};
```
_Note: This is not a tutorial on compiler design. This is not a nice AST design, but it's simple and short enough for our purposes._

We will also need some transformation functions that create these AST nodes:
```c++
expr_t* to_int_expr(token const& num) {
	return new num_expr_t(num);
}

// Left-folding variant
expr_t* to_bin_expr_l(expr_t* left, std::tuple<token, expr_t*> const& right) {
	return new bin_expr_t(std::get<0>(right).ty, left, std::get<1>(right));
}

// Right-folding variant
expr_t* to_bin_expr_r(std::tuple<expr_t*, token> const& left, expr_t* right) {
	return new bin_expr_t(std::get<1>(left).ty, std::get<0>(left), right);
}
```
The folding functions will clear up once we actually write down the parsers.

We need a way to recurse on the `expression` grammar element. A trick we can use is to wrap the whole function in the expression parser function because then we can simply refer to it. Recommendations of other ways to do recursion are welcomed. So we start by:
```c++
pv::result_type<expr_t*> expression(token_iterator it) {
	// Sub-rules come here...
}
```
Then we need to write the lowest level sub-rule, which is `atomic`. It's very simple, it's either a recursive call between parenthesis, or just a number literal:
```c++
constexpr auto atomic =
	  (term_v<token::lparen> & pv::cmb<expression> & term_v<token::rparen>)[pv::select<1>]
	| term_v<token::num>[pv::fn<to_int_expr>]
	;
```
Note, that we need to wrap the `expression` combinator in `cmb`, because it's just a function pointer. `cmb` makes it into a combinator.

The next rule is exponentiation. It's a right associative operation between atomic elements:
```c++
constexpr auto exponentiation =
	(pv::rep<std::vector>(atomic & term_v<token::expon>) & atomic)[pv::foldr(pv::fn<to_bin_expr_r>)]
	;
```

The lats two rules are almost identical, both multiplication and addition are left-associative:
```c++
constexpr auto multiplication =
	(exponentiation & pv::rep<std::vector>((term_v<token::mul> | term_v<token::div>) & exponentiation))[pv::foldl(pv::fn<to_bin_expr_l>)]
	;
constexpr auto addition =
	(multiplication & pv::rep<std::vector>((term_v<token::add> | term_v<token::sub>) & multiplication))[pv::foldl(pv::fn<to_bin_expr_l>)]
	;
```
Lastly, we just need to invoke addition and return it's result. The whole parser:
```c++
pv::result_type<expr_t*> expression(token_iterator it) {
	constexpr auto atomic =
		  (term_v<token::lparen> & pv::cmb<expression> & term_v<token::rparen>)[pv::select<1>]
		| term_v<token::num>[pv::fn<to_int_expr>]
		;
	constexpr auto exponentiation =
		(pv::rep<std::vector>(atomic & term_v<token::expon>) & atomic)[pv::foldr(pv::fn<to_bin_expr_r>)]
		;
	constexpr auto multiplication =
		(exponentiation & pv::rep<std::vector>((term_v<token::mul> | term_v<token::div>) & exponentiation))[pv::foldl(pv::fn<to_bin_expr_l>)]
		;
	constexpr auto addition =
		(multiplication & pv::rep<std::vector>((term_v<token::add> | term_v<token::sub>) & multiplication))[pv::foldl(pv::fn<to_bin_expr_l>)]
		;
	return addition(it);
}
```
Now let's see it evaluating something:
```c++
auto tokens = lex("2*(1+2)^3+1-2+3");
auto parser = pv::cmb<expression>;
auto result = parser(std::cbegin(tokens));

if (result) {
	std::puts("Success!");
	std::printf("Evaluates to: %lf\n", result->first->eval());
}
else {
	std::puts("Fail!");
}
```
The output we get is:
```
Success!
Evaluates to: 56.000000
```
Which is the expected value for this formula, obeying precedence and association rules.
