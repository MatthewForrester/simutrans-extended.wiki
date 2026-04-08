A place to snarkily remind myself of new and/or confusing keywords. Not guaranteed to be technically accurate. The page title is spelled oddly due to limitations in GitHub's software (you can't write ++), which is somehow appropriate.

Format: `keyword` *(What it doesn't mean)* What is does mean *q.v. another relevant keyword* Should be `a better keyword`

`constexpr` *(This is a constant expression, i.e. an expression that is commonly used in many different programmes without any variation)* This line will be calculated at compile time. Should be `atcompilation` or `atcomp`.

`double` *(A set of two identical things)* The type you **should** use for floating-point numbers. *q.v. float*

`float` *(The type you should use for floating-point numbers)* The type you shoud **not** use for floating-point numbers. *q.v. double*

`.push_back` *(When one part of the programme doesn't like what another part of the programme is doing [and complains about it](https://en.wiktionary.org/wiki/push_back), so roughly equivalent to an exception)* The method for adding an element to the end of a container. Should be `.add`

`static` *(This variable doesn't change after you initialize it, just like constants in other languages)* 1. This is a non-constant global variable, or a function, with internal linkage, so it isn't accessible outside this translation unit. 2. A variable that has a storage duration equal to the whole programme (even after it goes out of scope). (They are zero-initialized at programme start, but you need to properly initialize them somewhere) 3. Static member variable and functions, which are covered in a later lesson. Should be 1. `internal` 2. `permanent`.

`vector` *(A co-ordinate in 3-dimension space OR an object that has both direction and magnitude/speed/momentum)* An array of variable size. Should be `dynamic array` (yes, I know that's something else).

`void` *(This is something empty and therefore likely to be totally unimportant)* This indicates functions without a return value, which therefore exist for their side effects, and most of the important things in your programme will happen in them. Should be `function` or `fn`.

Not a keyword, but a concept
**Synchronous** *(In synchronized swimming, all the swimmers move in parallel at the same time, rather than queuing up to perform. When people say "synchronize watches" in a film, they mean that they all set their watches to the same time in parallel, rather than queuing up to set their watches one after other.)* Actions are carried out serially, and are queued up to be performed one after the other, never in parallel.