In this page we'll explore which info you can get from the `FileInclusionTimes.csv` and `FileInclusions.dgml` reports.

## `FileInclusionTimes.csv`

If we were to check the [sample file provided in the repo](https://github.com/MetanoKid/cpp-build-analyzer/blob/master/readme_samples/sample_output/FileInclusionTimes.csv) we could find something like this:

|File path|Average elapsed time (nanoseconds)|Minimum elapsed time (nanoseconds)|Maximum elapsed time (nanoseconds)|Standard deviation (nanoseconds)|Occurrences|
|---------|----------------------------------|----------------------------------|----------------------------------|--------------------------------|-----------|
|Z:\cpp-build-analyzer\src\AnalysisData\PCH\PCH.h|2080628500|2080628500|2080628500|0|1|
|Z:\cpp-build-analyzer\external_libraries\cxxopts\cxxopts.hpp|2008072800|2008072800|2008072800|0|1|
|Z:\cpp-build-analyzer\src\AnalysisExporter\PCH\PCH.h|1345494600|1345494600|1345494600|0|1|
|C:\Path\To\MSVC\include\iostream|948104200|948104200|948104200|0|1|
|Z:\cpp-build-analyzer\src\BuildAnalyzer\PCH\PCH.h|756691100|756691100|756691100|0|1|
|C:\Path\To\WindowsSDK\um\Windows.h|635602700|632748100|638457300|2854600|2|
|...|...|...|...|...|...|


