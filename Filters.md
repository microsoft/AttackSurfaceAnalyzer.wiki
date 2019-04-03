Filters are specified in the `filters.json` file, or equivalent provided file.
Note that you must have the full path.

[Platform][ActionType][ObjectType][PropertyOfObject][FilterType]

Here's some examples of things you can specify in your filters.

### Exclude a registry key and its sub-keys.
Note the format:
```
[Platform][ActionType][ResultType][Property][FilterType]
[Windows] [Scan]      [Registry]  [Key]     [Exclude] 
```
```
"Windows": {
    "Scan": {
      "Registry": {
        "Key": {
          "Exclude": [
            "HKEY_CLASSES_ROOT\\WOW6432Node\\Interface\\",
            "HKEY_LOCAL_MACHINE\\SYSTEM\\CurrentControlSet\\Control\\Class\\"
          ]
        }
      }
    }
  }
```  
Excluding a hive:
```
  "Hive": {
          "Exclude": [
            "ClassesRoot"
          ]
        }
```
