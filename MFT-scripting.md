# Documentation
## MtkFwTools Scripting
|Abbreviation|Command|Syntax|Meaning|Note|
|:----------:|:-----:|:----:|:-----:|:--:|
|rf|ReplaceFile|`rf /path/to/file`|Replaces a file from stock to port by specified path.|`*` means all files in directory.|
|rd|ReplaceDirectory|`rd /path/to/dir`|Replaces a directory from stock to port by specified path.|Replaces ALL directory, doesn't keep on previous files in port.|
|rt|ReplaceText|`rt /path/to/file RegExp [ReplacePattern]`|Replaces text in a specified port file path with regular expression with all matched (or just from **ReplacePattern**) text in a stock file.|Don't use slashes in begin and end of the **RegExp** (incorrect: `/.*?/gi`, correct: `.*?`).  **ReplacePattern** may include group number (`(.*?)` > `$1`) and all matched text (`123(\d+?)789` > `$?` > 123456789).|
|ex|ExecuteMft|`ex relative/path/to/script [ID]`|Executes one more MFT script by given path. You can specify an identifier of script (see command below).|Using relative path instead of an absolute is recommended.|
|tr|TerminateMft|`tr startedScriptId` **or** `tr path/to/script`|Terminates MFT script, started with command **ExecuteMft**.|Using the identifier of script is recommended.|
|dl|DownloadFile|`dl [protocol://]web.domain[:port][/path/to/file] [target/path]`|Downloads file from remote server to specified relative path.|Absolute path and `./`,`../` is prohibited in security purposes.  Downloaded file has **rw-rw----** rights.|
