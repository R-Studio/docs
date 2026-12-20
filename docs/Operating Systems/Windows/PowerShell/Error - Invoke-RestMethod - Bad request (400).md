# Error - Invoke-RestMethod - Bad request (400)

## Error

```text
Invoke-RestMethod : Der Remoteserver hat einen Fehler zurückgegeben: (400) Ungültige Anforderung.
In Zeile:88 Zeichen:9
+         Invoke-RestMethod -UseBasicParsing -Uri "https://jira.example.com ...
+         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : InvalidOperation: (System.Net.HttpWebRequest:HttpWebRequest) [Invoke-RestMethod], WebException
    + FullyQualifiedErrorId : WebCmdletWebResponseException,Microsoft.PowerShell.Commands.InvokeRestMethodCommand
```

## Cause

*If you use umlauts in a Invoke-RestMethod with JSON then the error can occurs*

For example:

```powershell
Invoke-RestMethod -UseBasicParsing -Uri "https://YourURL" -Headers $header -Body $JSON -ContentType application/json -Method Post
```

## Solution

- Add following encoding to your JSON-Object -> `([System.Text.Encoding]::UTF8.GetBytes($JSON))`

For example:

```powershell
Invoke-RestMethod -UseBasicParsing -Uri "https://YourURL" -Headers $header -Body ([System.Text.Encoding]::UTF8.GetBytes($JSON)) -ContentType application/json -Method Post
```

*More informationen: <https://stackoverflow.com/questions/15290185/invoke-webrequest-issue-with-special-characters-in-json>*
