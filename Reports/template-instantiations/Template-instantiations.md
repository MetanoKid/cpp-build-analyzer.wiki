In this page we'll explore which info you can get from the `TemplateInstantiations.csv` report.  
Please remember, this report is only available for traces collected using `vcperf /start /level3`.

To illustrate this report we're not using a file from the samples but an excerpt of a build from [this repo](https://github.com/randomascii/main/tree/main/xperf/vc_parallel_compiles).

|Specialization template|Primary template|Average elapsed time (nanoseconds)|Minimum elapsed time (nanoseconds)|Maximum elapsed time (nanoseconds)|Standard deviation (nanoseconds)|Occurrences|
|-----------------------|----------------|----------------------------------|----------------------------------|----------------------------------|--------------------------------|-----------|
|`struct FibSlow_t<0,18>`|`struct FibSlow_t`|979851092|432398746|1648260663|391363206|57|
|`struct FibSlow_t<0,17>`|`struct FibSlow_t`|601209664|266104705|1233790199|246879158|57|
|`struct FibSlow_t<0,16>`|`struct FibSlow_t`|381887075|169352494|827272533|163581544|57|
|`struct FibSlow_t<262144,16>`|`struct FibSlow_t`|376202998|153854964|723023213|173740109|57|
|...|...|...|...|...|...|...|

Similar to other reports, we have the average instantiation time and some related metrics.  
We can also see which specializations in particular take longer (and get instantiated more often), along their base template.  
Remember: these instantiations may be performed in parallel if you build with the `/MP` flag, so summing all occurrences together wouldn't yield a valid total.

To illustrate the table, let's take the sample timeline from the repo:

![Template instantiations in the flame graph](https://github.com/MetanoKid/cpp-build-analyzer/blob/master/readme_samples/flame-graph-template-instantiation.png "Template instantiations shown in a flame graph")

To the left you can see `struct FibSlow_t<0,18>`, which has a nested template that spans about 60% of its instantiation time.

### Rule of thumb

> **Specializations that get instantiated too many times and take long on average should be investigated.**

#### What now?

Once you've found some specialization that takes long to be instantiated, ask yourself:

  - Are there other specializations from the same primary template that also take long? Maybe the issue comes from the primary template.
  - Can we extract any part of these templated classes that are independent of the specialized type? Maybe these could be compiled only once from a template-less base class.
