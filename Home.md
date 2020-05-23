First steps to use [acmX](https://github.com/mfornet/acmx).

## Competitive Companion

Parsing problems and contests is done via [Competitive-Companion](https://github.com/jmerle/competitive-companion) extension.

-   Install the extension for your browser:
    -   [Chrome](https://chrome.google.com/webstore/detail/competitive-companion/cjnmckjndlpiamhfimnnjmnckgghkjbl)
    -   [Firefox](https://addons.mozilla.org/en-US/firefox/addon/competitive-companion/)
-   [Change the port used by the extension](https://github.com/jmerle/competitive-companion#custom-tools) to 10042. This is the port used by default in `acmX`. If you want to use any other port, open settings and update **acmx.companion.port**. This requires restart vscode to take effect. You should also change the port on the extension.

## Basic settings

It is recommended before start using this tool for the first time to configure some settings.

To configure settings:

1. Open the command pallette (Ctrl + Shift + P) and run **Preferences: Open Settings (UI)**
2. Type _acmx_ on the search bar and select _acmx_ to see all available settings.

Settings:

-   **acmx.configuration.library**: Path where all problems and contests will be created.
    Check [[ File Structure ]] to learn how problems and contests are stored.
    `$HOME` identifier will be expanded with environment variable `HOME`.

-   **acmx.template.solutionPath**: Template used to create main solution.
    Name of main solution will be the same of the name of the template in case it exists. If this field is empty it will use default c++ template.
    The extension of the file is used to determine the language of the program. Learn more about this in multiple language section.

    If you are using c++ this will look like: `/path/to/template/sol.cpp`.
    If your template involve multiple files [[ check how to use it | Languages#Multiple-Files-Template ]].

    <!-- TODO: Use link with anchor -->

Read about [[ all settings | Settings And Commands ]].

## Starting a new problem

Create a new problem or contest using competitive programming integration. If you want to work on a problem or contest that is not online, or is not supported by competitive companion use commands:

-   **ACMX: New Problem**: Create a problem from name. If a problem with this name already exist it is opened without overwriting.

-   **ACMX: New Contest**: Create a problem from name and number of problems. If a problem with this name already exist it is opened without overwriting.

## Custom compile and run command

To use custom commands modify relevant files at `~/.acmx/languages`. There should be one json file per language at this directory.

Each json file contains:

-   _ext_: Files that have this extension will use this configuration.
-   _preRun_: Command to be executed before running the solution. (Can be empty or missing).
-   _run_: Command to be executed to run the solution.

There are available several variables that can be used on the commands:

-   _\$CODE_: Path to the file with the source code.
-   _\$OUTPUT_: Path to the "binary" that is going to be generated. (If any).
-   _\$ATTIC_: Path to `attic` of current folder. This might be useful to generate all trash files that are generated some times.

Default configuration for c++ is:

```json
{
    "preRun": [
        "g++",
        "-fdiagnostics-color=always",
        "-std=c++17",
        "-DACMX",
        "$CODE",
        "-o",
        "$OUTPUT",
        "--debug"
    ],
    "run": ["$OUTPUT"],
    "ext": "cpp"
}
```

Feel free to modify these files and use your own configuration.

In general `language` directory is located in **acmx.configuration.homePath**. By default **acmx.configuration.homePath** points to `$HOME/.acmx`.

## Evaluate submission

To evaluate your submission against all test cases run command: **ACMX: Run** (`Ctrl + Alt + L`). If the solution is OK, it will be reported, together with the maximum time spent among all test cases.

![Ok example](wiki/images/ok.png)

If the solution is incorrect the layout will be updated, and the failing test case will be shown.

![Wrong Answer example](wiki/images/wa.png)

Go back to the previous layout (only showing the code) using command: **ACMX: View: Code**.

Possible verdicts are:

-   _OK_: All test cases passed.
-   _WA_: Wrong Answer. Checker exit code is not 0.
-   _TLE_: Time Limit Exceeded. Solution in at least one test case take more time that expected. Check below how to set time limit.
-   _RTE_: Run Time Error. Solution exit code is not 0 in at least one test case.
-   _FAIL_: Some other program fail to run (checker / generator / brute).

By default [checker used](https://github.com/MikeMirzayanov/testlib/blob/master/checkers/wcmp.cpp) compare outputs by tokens (so extra spaces are allowed). See how to use a [[ custom checker | Custom Checker ]].

All submissions will use same time limit. Use setting **acmx.run.timeLimit** to change it.
