Beguile can notify you every time it enters/leaves a feature section. This could be useful to perform setup/cleaning tasks.

To activate the hook function you must call the `beguile_enable_hook(...)` function passing the name of the function that you want to be notified on every triggered event.

If you want to disable the hook function you must call the `beguile_disable_hook()` function.

```c
#include "beguile.h"

void my_hook(BeguileHookType type, int is_child) { ... }

beguile_enable_hook(my_hook);

FeatureRunner
...
EndFeatureRunner
```

The function is called with two parameters:
 1. a `BeguileHookType` value for the current feature stage and
 2. a boolean that will be true if the hook is being called in the child forked process ([see sandboxed scenarios](../4-Sandboxed-scenarios-(fork-mode)))

The possible hook stages are:

* `BEGUILE_HOOK_BEFORE_FEATURE`
* `BEGUILE_HOOK_AFTER_FEATURE`
* `BEGUILE_HOOK_BEFORE_SCENARIO`
* `BEGUILE_HOOK_AFTER_SCENARIO`
* `BEGUILE_HOOK_BEFORE_BACKGROUND`
* `BEGUILE_HOOK_AFTER_BACKGROUND`
* `BEGUILE_HOOK_BEFORE_STEP`
* `BEGUILE_HOOK_AFTER_STEP`
