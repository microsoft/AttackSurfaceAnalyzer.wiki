Filters are specified in the `filters.json` file, or equivalent provided file.

Filters are loaded into Regex objects and used to compare against potential results before processing. Attack Surface Analyzer comes with a default set of filters, but you can choose to provide your own or modify the default based on your needs.

Here's some examples of things you can specify in your filters.

### Exclude a registry key and its sub-keys.
Note the format:
```
[Platform][ActionType][ResultType][Property][FilterType]
[Windows] [Scan]      [Registry]  [Key]     [Exclude] 
```
```
"WINDOWS": {
    "Scan": {
      "Registry": {
        "Key": {
          "Exclude": [
            "HKEY_CLASSES_ROOT\\\\WOW6432Node\\\\Interface\\\\",
            "HKEY_LOCAL_MACHINE\\\\SYSTEM\\\\CurrentControlSet\\\\Control\\\\Class\\\\"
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
### Exclude some files
```
 "LINUX": {
    "Scan": {
      "File": {
        "Path": {
          "Exclude": [
            "^/proc/",
            "^/usr/share/", 
            "^/usr/src/", 
            "^/snap/", 
            "^/run/systemd/", 
            "^/run/udev/"
          ]
        }
      }
    }
  }
```