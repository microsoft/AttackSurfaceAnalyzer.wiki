# Getting Started

## Getting AsaLib

Search Nuget for [Microsoft.CST.AttackSurfaceAnalyzer](https://www.nuget.org/packages/Microsoft.CST.AttackSurfaceAnalyzer/).

## API Documentation

API Documentation is available at [https://microsoft.github.io/AttackSurfaceAnalyzer/](https://microsoft.github.io/AttackSurfaceAnalyzer/).

# Using AsaLib

Setting up for using the database
```
DatabaseManager.Setup(dbPath);
```
For logging messages (optional)
```
Logger.Setup(false, true);
Strings.Setup();
```
Disable telemetry (optional)
```
AsaTelemetry.Setup(test: true);
```
## Collecting
Without writing to the database
```
var fsc = new CertificateCollector();
fsc.Execute();
ConcurrentQueue<CollectObject> results = fsc.Results;
```
With writing to the database.  Note that Write is a non-blocking operation.  When writing is complete HasElements will be false.
```
fsc.Results.AsParallel().ForAll(x => DatabaseManager.Write(x, FirstRunId));
while (DatabaseManager.HasElements)
{
    Thread.Sleep(1);
}
```
## Comparing
Comparison is performed directly from the database.
```
BaseCompare bc = new BaseCompare();
if (!bc.TryCompare(FirstRunId, SecondRunId))
{
    // Error while comparing
}
else
{
    var results = bc.Results;
}
```