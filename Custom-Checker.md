By default a [checker that compares by token](https://github.com/MikeMirzayanov/testlib/blob/master/checkers/wcmp.cpp) is used. To create a custom checker take into account that the api used is the same as the api used by binaries compiled with [`testlib.h`](https://github.com/MikeMirzayanov/testlib#checker).

To create a custom checker, create the checker file, and modify [[ attic/config.json | Config ]] to let **acmX** which checker to use.

<!-- TODO: Implement right click: Select checker. Explain -->
<!-- TODO: Explain the checker API. -->
<!-- TODO: Give some examples -->
