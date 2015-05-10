Beguile allows to specify features in languages other than english. To switch the language you must define a token of the form `BEGUILE_LANG_XX` before the `#include "beguile.h"` line. *XX* is the two-letter code of the language.

```c
#define BEGUILE_LANG_ES
#include "beguile.h"

FeatureRunner

Caracteristica ("Aritmética de enteros")
    Escenario ("Suma de enteros")
        Dado (int i = 5)
        Cuando (i += 10)
        Entonces (i deberia_ser(15))
    FinEscenario

    Escenario ("Multiplicación de enteros")
        Dado (int x = 20)
        Y (int y = 50)
        Cuando (int z = x * y)
        Entonces (z deberia_ser(1000))
    FinEscenario
FinCaracteristica

EndFeatureRunner
```

Current available languages are:

* [English](../blob/master/src/lang_en.h) (default)
* [Spanish](../blob/master/src/lang_es.h)

Please, contribute with your own!



