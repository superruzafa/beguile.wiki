### Features

A feature is the description of a requirement that want to be achieved and its behavior.
In Beguile, a feature is defined by the `Feature(...)` and `EndFeature` pair of macros. Ideally a file should contain only a single feature but in fact it can contain as much features as you want.

```c
Feature ("feature name")
   ...
EndFeature

Feature ("another feature")
   ...
EndFeature
```

Inside a feature you can put as much scenarios as you want.

### Scenarios

A scenario is an example of one of the feature's expected behaviors.
In Beguile is defined by the `Scenario(...)` and `EndScenario` pair of macros.
Each scenario can contain zero or more steps.

```c
Feature ("feature name")
    Scenario ("first example")
        ...
    EndScenario
    Scenario ("second example")
        ...
    EndScenario
    ...
EndFeature
```

### Steps (given, when, then)

The steps are used for describe states, perform actions and check behaviors.

To define an step you should use one of the following macros:
* `Given(...)` should be used to describe an initial state.
* `When(...)` should be used to do actions according an expected behavior.
* `Then(...)` should be used to check that the outcome you were expected happened. It's usually used along with asserts.

You can use also the `And(...)` and `But(...)` step macros to improve the readability of the scenario.

Internally, Beguile makes no distinction between all those keywords but, for sake of readability, you shouldn't. Functionality is the same but semantically they have different meanings.

The part that goes inside a step must be real evaluable C code.

```c
Feature ("feature name")
    Scenario ("first example")
        Given (a_precondition())
        When (some_action())
        Then (some_outcome_should_happen())
    EndScenario
EndFeature
```

### Backgrounds

A background is a way to describe an initial state common to all of the scenarios in the feature. Like scenarios, backgrounds can contain steps that will be executed before every scenario in the feature.

You can define a background with the `Background` and `EndBackground` pair of tags.
The background section is optional and a feature should contain only one.
If a feature has a background then it must be defined before any scenario.

```c
Feature ("feature name")
    Background
        ...
    EndBackground
```

### Asserts

Asserts allow to verify whether the behavior is the expected or not. Ideally they should be used along with a `Then(...)`.

Beguile comes with a predefined set of asserts:

| Assert                                  | What it checks                        |
|-----------------------------------------|---------------------------------------|
| `should_be_equal_to(x)`                 | `value == x`                          |
| `should_be(x)`                          | Alias for `should_be_equal_to(x)`     |
| `should_not_be_equal_to(x)`             | `value != x`                          |
| `should_not_be(x)`                      | Alias for `should_not_be_equal_to(x)` |
| `should_be_greater_than(x)`             | `value > x`                           |
| `should_be_greater_or_equal_than(x)`    | `value >= x`                          |
| `should_be_less_than(x)`                | `value < x`                           |
| `should_be_less_or_equal_than(x)`       | `value <= x`                          |
| `should_be_null`                        | `value == NULL`                       |
| `shouldnt_be_null`                      | `value != NULL`                       |


