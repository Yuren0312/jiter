---
# Show the methods of `LosslessFloat` (h4) in the docs site's on-page table of contents.
tableOfContents:
  minHeadingLevel: 2
  maxHeadingLevel: 4
---

# Python API

Everything the `jiter` package exports.
The guides are [parsing JSON](../python/parsing.md), [partial JSON](../python/partial.md),
[floats](../python/floats.md) and [the string cache](../python/string-cache.md).

`jiter.__version__` is the version of the package, as a `str`.

::: jiter
    options:
        members:
            - from_json
            - loads
            - LosslessFloat
            - cache_clear
            - cache_usage
