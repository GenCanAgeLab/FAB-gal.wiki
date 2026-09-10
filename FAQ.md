**BiaPy does not find the input images even if all seems correct**

Sometimes even if all routes are correct, while executing FAB-gal jupyter notebook you get an error that says that the input file cannot be found. This issue arises because Windows has a default limit of characters for path length and as BiaPy generates a lot of intermediate folders this limit can sometimes be overpassed, specially if you use long run or experiment names.
In this case, we recommend to follow [Windows instructions](https://learn.microsoft.com/en-us/windows/win32/fileio/maximum-file-path-limitation?tabs=registry) to manage this problem or to simply shorten the length of the experiment or run name.

