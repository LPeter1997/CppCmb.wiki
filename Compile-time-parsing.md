The library is capable of parsing and transforming input completely at compile-time. The interface is very similar to the run-time parser, so we won't go over the [very basics](https://github.com/LPeter1997/CppCmb/wiki/Basic-usage) here.

# The interface

The compile-time module is the `combinator_comptime` structure. It requires a collection type that will be both the input and output wrapper type (you could use `std::tuple` for example). From now on we will assume the following module alias:
```c++
using ct = cppcmb::combinator_comptime<std::tuple>;
```

Every parser returns with a `result_type` that has three constants defined:
 * `success`: A bool that indicates if the combinator succeeded.
 * `result`: The resulting type of the parser. As we cannot return values, we need to type-encode our results.
 * `remaining`: The remaining input type.

# Higher-order combinators

Combinators that combine other combinators define the resulting parser as a type alias called `cmb`. For example sequencing two `one` combinators:
```c++
template <typename Input>
using parser = typename ct::seq<ct::one, ct::one>::cmb<Input>;
```

# Transformations

Transformations require that the result is defined as a type alias called `type`. There is no need to explicitly annotate failing transformations, just simply define the result as `map_fail`. For example, if we want to transform `A` elements to `D`, but fail if the provided type is not `A`:
```c++
template <typename T>
struct transform_to_d_if_a {
	using type = ct::map_fail;
};

template <>
struct transform_to_d_if_a<A> {
	using type = D;
};
```

Higher-order transformations define the actual combinator type as an alias called `fn`. For example, selecting only the first and third elements:
```c++
using result = ct::map</* parse something */, ct::select<0, 2>::template fn>::cmb<input>;
```

`filter` requires that the predicate has a bool, called `value` defined to indicate the filter's acceptance.