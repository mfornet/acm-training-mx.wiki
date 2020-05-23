For every problem there is a config file stored at: `attic/config.json`. This file contains relevant information about the problem that will be used by **acmX**. In particular it has:

```json
{
  "mainSolution": {
    "value": ""
  },
  "bruteSolution": {
    "value": ""
  },
  "generator": {
    "value": ""
  },
  "checker": {
    "value": ""
  }
}
```

Some of this fields might be omitted.

- __mainSolution.value__ Path to main solution. If omitted **acmX** will try to search for `sol.cpp` by default.
- __bruteSolution.value__ Path to brute solution.
- __generator.value__ Path to generator.
- __checker.value__ Path to checker. If omitted [`wcmp`](https://github.com/MikeMirzayanov/testlib/blob/master/checkers/wcmp.cpp) will be used instead.

Users are not expected to modify this file by hand, but yet, it might be useful some times.

<!-- Add field as they are being added -->