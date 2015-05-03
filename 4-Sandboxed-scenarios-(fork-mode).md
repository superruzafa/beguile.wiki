By default, Beguile runs each scenario in a separate process. This prevents the whole feature from being broken if a fatal error occurs while running a single scenario.

```c
Feature (...)
  Scenario ("this will fail")              // <- this runs in a child process
    Given (char *null_ptr = NULL)
    When (null_ptr[200] = 'X')             // <- SIGSEGV signal. Child process dies with exit -1
    Then (null_ptr[200] should_be('X'))    // <- this point is not reached
  EndScenario

  Scenario ("continue with this scenario") // <- Beguile continues with this scenario
    Given (...)
  EndScenario
EndFeature
```

The fork mode can be disabled by calling `beguile_disable_fork()`. By doing this, all scenarios will be executed in the same space address than the parent process. This means that if a scenario receives a signal, the whole feature will be broken.

The fork mode can be activated again by calling `beguile_enable_fork()`.

