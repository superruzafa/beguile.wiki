Beguile allows to run only some features or scenarios using tags.

To tag a feature or scenario you must use the `tag(...)` macro just before the `Feature(...)` or `Scenario(...)` macro, defining as much tags as you want.

To specify the tag(s) that will be used to filter the tagged features/scenarios you must use the `beguile_enable_tag(...)`. For disable the tag(s) use `beguile_disable_tag()`.

```c
beguile_enable_tag("important");

tag("important")    
Feature (...)       // <- this feature and all its scenarios will be executed
  // Scenarios
EndFeature

Feature (...)       // <- this feature will not be executed
  // Scenarios
EndFeature

Feature (...)       // <- this feature shouldn't be executed but...
  tag("important", "other_tag")
  Scenario (...)    // <- since this scenario is tagged with "important" it will be executed
  EndScenario

  Scenario (...)    // <- but not this one
  EndScenario
EndFeature
```
The tag filtering only works if you set at least one tag with the `beguile_enable_tag(...)` function. If no tag is provided or you call `beguile_disable_tag()` all features and scenarios will be executed, regardless they are tagged or not.

