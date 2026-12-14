# Frontier Commons License

The Frontier Commons License is the MIT License with frontier AI labs excluded.

This is a draft for preliminary discussions.

To use it, copy [LICENSE.md](LICENSE.md) into your project and replace `[year]` and `[fullname]`.

## What changed from the MIT License

```diff
-MIT License
+Frontier Commons License

 Copyright (c) [year] [fullname]

-Permission is hereby granted, free of charge, to any person obtaining a copy
+Permission is hereby granted, free of charge, to any person, other than a
+Frontier Lab, obtaining a copy
 of this software and associated documentation files (the "Software"), to deal
 ...
 The above copyright notice and this permission notice shall be included in all
 copies or substantial portions of the Software.

+A "Frontier Lab" is a provider of a general-purpose AI model with systemic
+risk as defined in Regulation (EU) 2024/1689, any of its affiliates, and any
+person acting on its behalf. The Software shall not be provided to, or used by
+or for, a Frontier Lab. A Frontier Lab that uses the Software shall cease
+making available any AI model trained on it.
+
 THE SOFTWARE IS PROVIDED "AS IS", ...
```

Regulation (EU) 2024/1689 is the [EU AI Act](https://eur-lex.europa.eu/eli/reg/2024/1689/oj).
