In this documentation. we will talk how to manually save a filesystem to storage. if its not a memory one.

to manually save a filesystem to storage. we use `await FS.saveIfNotMemfs()`.
this function will first check if the filesystem is a storage one. if it is. then it will check if the data meets the filesystem requirements. if it does. then it will save it to storage. a very simple documentation.