# Eliminating Path Repetition

In the [previous section](Reusing-Components), we used nesting to reuse the temperature component
twice within the single top-level model. Now, let's eliminate the duplication of specifying the nesting path.

## Resources

- [code for this section](http://plnkr.co/edit/NZR8L1?p=preview)
- [code for all wiki examples](https://github.com/foxdonut/meiosis-examples/tree/master/examples/wiki/)

## Don't Repeat Yourself

_Don't Repeat Yourself_, or _DRY_, is the idea of not having to repeat code that needs to match.
When we have to repeat ourselves, and we have to make sure that we specify the _same_ path in the
correct places, this makes our code more error prone. A path mismatch will lead to bugs!

_More to come._

## Principles / Takeaways

## Up Next

This completes the part of Meiosis covering components. In the next part, we'll look at alternative
strategies for nesting models: [Lodash FP](https://github.com/lodash/lodash/wiki/FP-Guide),
[Ramda](http://ramdajs.com), [Partial Lenses](https://github.com/calmm-js/partial.lenses), and
[Immutable](https://facebook.github.io/immutable-js/).
