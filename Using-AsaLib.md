# Getting Started

## Getting AsaLib

Search Nuget for [Microsoft.CST.AttackSurfaceAnalyzer](https://www.nuget.org/packages/Microsoft.CST.AttackSurfaceAnalyzer/).

## API Documentation

API Documentation is available at [https://microsoft.github.io/AttackSurfaceAnalyzer/](https://microsoft.github.io/AttackSurfaceAnalyzer/).

# Using AsaLib

Setting up for using the database (optional)
```csharp
DatabaseManager.Setup(dbPath);
```
For logging messages (optional)
```csharp
Logger.Setup(false, true);
Strings.Setup();
```
Disable telemetry (optional)
```csharp
AsaTelemetry.Setup(test: true);
```
## Collecting
You can perform collection and get the results in memory.
```csharp
var cc = new CertificateCollector();
cc.Execute();
ConcurrentQueue<CollectObject> results = cc.Results;
```
You can also choose to write the results to the database.
```csharp
cc.Results.AsParallel().ForAll(x => DatabaseManager.Write(x, FirstRunId));
while (DatabaseManager.HasElements)
{
    Thread.Sleep(1);
}
```
## Comparing
From the database
```csharp
BaseCompare bc = new BaseCompare();
if (!bc.TryCompare(FirstRunId, SecondRunId))
{
    // Error while comparing
}
else
{
    ConcurrentDictionary<(RESULT_TYPE, CHANGE_TYPE), ConcurrentQueue<CompareResult>> results = bc.Results;
}
```
From memory
```csharp
IEnumerable<(CollectObject,string)> DifferentItems = ...
IEnumerable<(CollectObject,CollectObject)> ModifiedItems = ...

BaseCompare bc = new BaseCompare();
bc.Compare(DifferentItems,ModifiedItems,FirstRunId,SecondRunId)

ConcurrentDictionary<(RESULT_TYPE, CHANGE_TYPE), ConcurrentQueue<CompareResult>> results = bc.Results;
```

## Analyzing
Analysis is performed on `CompareResult` objects.
```csharp
BaseCompare bc = new BaseCompare();
bc.Compare(DifferentItems,ModifiedItems,FirstRunId,SecondRunId);

Analyzer analyzer = new Analyzer(PLATFORM.WINDOWS, pathToAnalysisFile);

if (analyzer.VerifyRules().Any()){
   // Error With Rules
}
else {
    foreach (var key in bc.Results.Keys)
    {
        if (bc.Results[key] is ConcurrentQueue<CompareResult> queue)
        {
            Parallel.ForEach(queue, (res) =>
            {
                res.Rules = analyzer.Analyze(res);
                res.Analysis = res.Rules.Max(x => x.Flag);
            });
        }
    }
}

```