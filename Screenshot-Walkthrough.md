This page has screenshots with a step-by-step walkthrough to do an AttackSurfaceAnalyzer analysis for a single directory, collecting only files.

1. First perform your baseline scan. This baseline scan collects files `-f` only in the relative directory `test`, which we can see begins empty (for this demonstration).
![image](https://github.com/microsoft/AttackSurfaceAnalyzer/assets/98900/baf20d36-0e06-435d-b1a6-71a925436894)
![image](https://github.com/microsoft/AttackSurfaceAnalyzer/assets/98900/21df0863-b5e4-4002-a8a0-fbb1d086f08a)
2. Next perform your test actions. In this case we create an unsigned binary into the directory.
![image](https://github.com/microsoft/AttackSurfaceAnalyzer/assets/98900/4b3d105f-861f-4281-88f9-87e5add9a7d0)
3. Next we perform our compare scan using the same arguments as the baseline scan. 
![image](https://github.com/microsoft/AttackSurfaceAnalyzer/assets/98900/41d86d07-6525-4f82-adec-d8780eedf18c)
4. Now we can perform a comparison between the two runs and run the analyses built into ASA. When running `export-collect` you can specify the runId, when not specified it will compare the latest two collection runs. In this case, we've chosen to output sarif using the `--outputsarif` argument.
![image](https://github.com/microsoft/AttackSurfaceAnalyzer/assets/98900/07863680-a8c7-43da-a482-53d579ef317d)
5. View the sarif in the sarif viewer of your choice, for example, the [Sarif Web Component](https://microsoft.github.io/sarif-web-component/).
![image](https://github.com/microsoft/AttackSurfaceAnalyzer/assets/98900/be88a83a-57a2-48a6-a62f-0ba6644d40d2)

