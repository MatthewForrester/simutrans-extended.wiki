A place to snarkily remind myself of new and/or confusing keywords. Not guaranteed to be technically accurate. The page title is spelled oddly due to limitations in GitHub's software (you can't write ++), which is somehow appropriate.

Format: `keyword` *(What it doesn't mean)* What is does mean *q.v. another relevant keyword* Should be `a better keyword`

`constexpr` *(This is a constant expression, i.e. an expression that is commonly used in many different programmes without any variation)* This line will be calculated at compile time. Should be `atcompilation` or `atcomp`.

`double` *(A set of two identical things)* The type you **should** use for floating-point numbers. *q.v. float*

`float` *(The type you should use for floating-point numbers)* The type you shoud **not** use for floating-point numbers. *q.v. double*

`.push_back` *(When one part of the programme doesn't like what another part of the programme is doing [and complains about it](https://en.wiktionary.org/wiki/push_back), so roughly equivalent to an exception)* The method for adding an element to the end of a container. Should be `.add`

`vector` *(A co-ordinate in 3-dimension space OR an object that has both direction and magnitude/speed/momentum)* An array of variable size. Should be `dynamic array` (yes, I know that's something else).

`void` *(This is something empty and therefore likely to be totally unimportant)* This indicates functions without a return value, which therefore exist for their side effects, and most of the important things in your programme will happen in them. Should be `function` or `fn`.