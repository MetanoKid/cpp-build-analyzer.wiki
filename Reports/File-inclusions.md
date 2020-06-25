In this page we'll explore which info you can get from the `FileInclusionTimes.csv` and `FileInclusions.dgml` reports.

## `FileInclusionTimes.csv`

If we were to check the [sample file provided in the repo](https://github.com/MetanoKid/cpp-build-analyzer/blob/master/readme_samples/sample_output/FileInclusionTimes.csv) we could find something like this:

|File path|Average elapsed time (nanoseconds)|Minimum elapsed time (nanoseconds)|Maximum elapsed time (nanoseconds)|Standard deviation (nanoseconds)|Occurrences|
|---------|----------------------------------|----------------------------------|----------------------------------|--------------------------------|-----------|
|`Z:\cpp-build-analyzer\src\AnalysisData\PCH\PCH.h`|2080628500|2080628500|2080628500|0|1|
|`C:\Path\To\MSVC\include\iostream`|948104200|948104200|948104200|0|1|
|`C:\Path\To\WindowsSDK\um\Windows.h`|635602700|632748100|638457300|2854600|2|
|...|...|...|...|...|...|

These represent the time it took to perform the `#include` to each file, how long did they take and how many times it was included.

Let's check a more interesting example:

|File path|Average elapsed time (nanoseconds)|Minimum elapsed time (nanoseconds)|Maximum elapsed time (nanoseconds)|Standard deviation (nanoseconds)|Occurrences|
|---------|----------------------------------|----------------------------------|----------------------------------|--------------------------------|-----------|
|C:\Path\To\WindowsSDK\shared\poppack.h|84538|70800|192200|18545|68|
|Z:\cpp-build-analyzer\src\AnalysisData\BuildTimeline\TimelineTypes.h|640210|77500|1310700|393882|10|
|Z:\cpp-build-analyzer\src\AnalysisData\BuildTimeline\TimelineEntry.h|50702300|21525800|97417500|23779099|7|
|...|...|...|...|...|...|

We can see these were included several times (`68`, `10`, `7`).
Because the build we recorded had the `/MP` compiler flag enabled, files were compiled in parallel. That means some of these files may've been included by two different files at the same time.
We can't sum all occurrences together, because that would only give us a valid number in a sequential compilation.

The main metrics here are the `Average elapsed time` and the `Occurrences`.
The rule of thumb is: _if you have a file with a lot of occurrences and a high average, that file is causing you issues_.
