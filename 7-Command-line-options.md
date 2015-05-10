Executables produced by Beguile accept command line arguments:

    $ gcc feature.c -o feature
    $ ./feature --help
    ./feature - Beguile 0.2.0
    Usage: ./spanish [OPTION]... [TAGS]...
      -h, --help                 show this help
      -s, --silent               do not print features
      -f, --no-fork              do not fork 

You can filter features/scenarios by providing one or more [tags](6-Tags) after the executable:

    $ ./feature important        # equivalent to beguile_enable_tag("important")
    $ ./feature my-tag other-tag # equivalent to beguile_enable_tag("my-tag", "other-tag")

Command line options are automatically parsed when you use the `FeatureRunner` in your program. In case you don't use it (because you're using`FeatureRunnerHeader` for example) you can still parse the command line options using the macro `beguile_parse_options(...)` function:

```c
int main(int argc, char **argv)
{
    beguile_parse_options(argc, argv);

    FeatureRunnerHeader
       ...
    FeatureRunnerFooter
}
```