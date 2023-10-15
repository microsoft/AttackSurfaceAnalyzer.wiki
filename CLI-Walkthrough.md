This page has screenshots with a step-by-step demonstration for doing a simple file system analysis with AttackSurfaceAnalyzer.

1. First perform your baseline scan. This baseline scan collects files `-f` only in the relative directory `test`, which we can see begins empty (for this demonstration). `asa collect -f --directories test`
![image](https://github.com/microsoft/AttackSurfaceAnalyzer/assets/98900/baf20d36-0e06-435d-b1a6-71a925436894)
![image](https://github.com/microsoft/AttackSurfaceAnalyzer/assets/98900/21df0863-b5e4-4002-a8a0-fbb1d086f08a)
2. Next perform your test actions. In this case we create an unsigned binary and a text file in the directory.
![image](https://github.com/microsoft/AttackSurfaceAnalyzer/assets/98900/d7808ac1-2e0d-4f0e-b850-30a31fa50376)
3. Next we perform our compare scan using the same arguments as the baseline scan. `asa collect -f --directories test`
![image](https://github.com/microsoft/AttackSurfaceAnalyzer/assets/98900/41d86d07-6525-4f82-adec-d8780eedf18c)
4. Now we can perform a comparison between the two runs and run the analyses built into ASA. When running `export-collect` you can specify the runId, when not specified it will compare the latest two collection runs. In this case, we've chosen to output sarif using the `--outputsarif` argument. `asa export-collect --outputsarif`
![image](https://github.com/microsoft/AttackSurfaceAnalyzer/assets/98900/07863680-a8c7-43da-a482-53d579ef317d)
5. View the sarif in the sarif viewer of your choice, for example, the [Sarif Web Component](https://microsoft.github.io/sarif-web-component/).
![image](https://github.com/microsoft/AttackSurfaceAnalyzer/assets/98900/f62ff88c-5f7c-47e8-b2e5-aefb1c0ac579)
6. The default report includes changes to the system that did not match a rule, with their defeault severity level from the ruleset. To exclude those findings add `--disableimplicitfindings` like `asa export-collect --outputsarif --disableimplicitfindings`
![image](https://github.com/microsoft/AttackSurfaceAnalyzer/assets/98900/640d06c8-df0f-4889-b722-57e4d1294234)

