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
List<CollectObject> results = cc.Results;
```
You can also choose to write the results to the database. Note that the database writes asynchronously, you can use `WaitUntilFlushed()` to sleep the main thread until the queue has been flushed.
```csharp
DatabaseManager.BeginTransaction();
cc.Results.AsParallel().ForAll(x => DatabaseManager.Write(x, FirstRunId));
DatabaseManager.WaitUntilFlushed();
DatabaseManager.Commit();
```
## Comparing
From the database
```csharp
BaseCompare bc = new BaseCompare();
if (bc.TryCompare(FirstRunId, SecondRunId))
{
    ConcurrentDictionary<(RESULT_TYPE, CHANGE_TYPE), List<CompareResult>> results = bc.Results;
}
else
{
    // There was some error while comparing
}
```
From memory
```csharp
IEnumerable<CollectObject> FirstRunItems = collector1.Results;
IEnumerable<CollectObject> SecondRunItems = collector2.Results;

BaseCompare bc = new BaseCompare();
bc.Compare(FirstRunItems, FirstRunItems, FirstRunId, SecondRunId);

ConcurrentDictionary<(RESULT_TYPE, CHANGE_TYPE), List<CompareResult>> results = bc.Results;
```

## Analyzing
Analysis is performed on `CompareResult` objects from Comparing, the code below updates the `CompareResult`s with their analysis status in place.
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
        if (bc.Results[key] is List<CompareResult> queue)
        {
            queue.AsParallel().ForAll(res =>
            {
                res.Rules = analyzer.Analyze(res);
                res.Analysis = res.Rules.Max(x => x.Flag);
            });
        }
    }
}
```