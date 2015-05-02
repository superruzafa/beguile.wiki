Features can be run in two ways:

### Standalone

In this way you must include the beguile.h file and enclose your features between `FeatureRunner` and `EndFeatureRunner`.

This file once compiled and executed will return `EXIT_SUCCESS` when all your feature's run with no error or `EXIT_FAILURE` if there was at least one error.

```c
#include "beguile.h"

FeatureRunner

Feature (...)
   ...
EndFeature

EndFeatureRunner
```

### Non-standalone

In this way you can think about features as it they were C statements. You can put them inside functions and do other logic. The only requirement is that you must enclose your features between `FeatureRunnerHeader` and `FeatureRunnerFooter`:

```c
#include "beguile.h"

int my_feature()
{
    FeatureRunnerHeader
    Feature (...)
        ...
    EndFeature
    FeatureRunnerFooter  // <- this returns EXIT_SUCCESS or EXIT_FAILURE
}

int main()
{
    return my_feature();
}
```

