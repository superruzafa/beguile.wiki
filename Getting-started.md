Beguile is, in essence, a collection of C macros to write simple, concise and beautiful BDD features.
A feature is basically a .c file containing the Beguile macros:

```c
#include "beguile.h"

FeatureRunner

Feature ("Integer arithmetic")
    Scenario ("Integers addition")
        Given (int i = 5)
        When (i += 10)
        Then (i should_be(15))
    EndScenario

    Scenario ("Integers multiplication")
        Given (int x = 20)
        And (int y = 50)
        When (int z = x * y)
        Then (z should_be(1000))
    EndScenario
EndFeature

EndFeatureRunner
```

Once you compile this .c file you'll get a fully executable file.
If you run this file you would get an output like this:

    $ gcc feature.c -o feature
    $ ./feature
    Feature: Integer arithmetic
      Scenario: Integers addition
        Given int i = 5
        When i += 10
        Then i should be 15 OK
    
      Scenario: Integers multiplication
        Given int x = 20
        And int y = 50
        When int z = x * y
        Then z should be 1000 OK
    
    1 features (all passed)
    2 scenarios (all passed)
    7 steps (all passed)
