# Programming language concepts

Use these to describe a design. Look for your own examples in the notebook and in your code.

| Concept | Meaning | Question to ask |
|---|---|---|
| Abstraction barrier | Users rely on what a part does, not how | Can I change the inside without breaking the caller? |
| Modularity | Each part has one clear responsibility | Can I describe this part in one sentence? |
| Compositionality | Large behaviour comes from combining small parts | Does one part's output fit the next part's input? |
| Parameterization | Values are passed in, not fixed inside | What must I edit to use another dataset? |
| Side effect | A change outside a function's return value | Does this write files, install packages, or change folders? |
| Mutable state | Values that change while a program runs | Does the result depend on which cell ran earlier? |
| Name binding | Which object a name refers to | Which installed version does this import use? |
| Declarative style | Describe what is wanted, not each step | Can a reader understand the run from its settings? |
| Execution semantics | What running the program means, and in what order | What happens if a step is repeated or skipped? |

Every choice has a cost. More flexibility can mean more settings to understand, and more control can mean less freedom.
