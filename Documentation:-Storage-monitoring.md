now lets learn about storage monitoring.  here you will learn how to check the maximum storage usage, current storage usage, and remaining storage usage. if you have other methods. you can use the `FS.data` object to retreive the Filesystem data.

lets start off with reading the current storage usage. to read the current storage usage. we use `FS.getSizeInBytes()`. this will return the amount of storage inuse by the filesystem as byte amount.

now lets talk about the max space. the max space is set by the config. to get the max space. use `await FS.getMaxSpaceInBytes()`. this function will check the config and return the maximum storage usage for every filesystem in byte amount.

and the final one. remaining space. to check the remaining space. we use `await FS.getRemainingSpaceInBytes()`. this function will get the amount of storage inuse by the filesystem. and maximum storage for all filesystems from config. and calculate how much space is remaining. and return the value.