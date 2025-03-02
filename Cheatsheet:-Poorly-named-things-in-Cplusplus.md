A place to snarkily remind myself of new and/or confusing keywords. Not guaranteed to be technically accurate. The page title is spelled oddly due to limitations in GitHub's software (you can't write ++), which is somehow appropriate.

Format: `keyword` *(What it doesn't mean)* What is does mean *q.v. another relevant keyword* Should be `a better keyword`

`constexpr` *(This is a constant expression, i.e. an expression that it commonly used in many different programmes without any variation)* This line will be calculated at compile time. Should be `atcompilation` or `atcomp`.

`double` *(A set of two identical things)* The type you **should** use for floating-point numbers. *q.v. float*

`float` *(The type you should use for floating-point numbers)* The type you shoud **not** use for floating-point numbers. *q.v. double*

`void` *(This is something empty and therefore likely to be totally unimportant)* This indicates functions without a return value, which therefore exist for their side effects, and most of the important things in your programme will happen in them. Should be `function` or `fn`.