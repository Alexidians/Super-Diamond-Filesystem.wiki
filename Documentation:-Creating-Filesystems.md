the first step to use SuperDiamondFS Library is to know how to create filesystems. in this documentation. you will learn how to create SuperDiamondFS Filesystems.

first we will talk about creating Memory Filesystems. memory filesystems are filesystems that are only tied to an object. to simply create a memory Filesystem. we use:
`SuperDiamondFS.creatememFS()`
it will create a new instance of SuperDiamondFSFilesystem using parameters to make it a memory filesystem. and the function will return it.

to create a memory filesystem via constructor. use the SuperDiamondFSFilesystem constructor. check the example below:
`new SuperDiamondFSFilesystem("MyMemFilesystem", {}, true)`
as we can see. the first parameter is the name of the filesystem. it is mostly used for storage filesystems. but we will get to storage filesystems later. the second parameter is the data. when we enter {} it states that the there is no data. this parameter will mostly be  useless when using the constructor as the data property names and content if string is encoded. encodings are explained in another documentation. and the third parameter is whether the filesystem is memory or storage.

now lets talk about creating storage filesystems. storage filesystems are filesystems that will be stored on client for any session. to simply create a storage filesystem. check the code below:
`new SuperDiamondFS.createstorageFS("MyStorageFS")`
as you can see. theres an parameter.  the parameter contains the name under which the Filesystem will be stored. to create a storage filesystem via constructor. you can see the code below:
`new SuperDiamondFSFilesystem("MyStorageFS", {}, false)`
as you can see the parameters contain a name, data but the third parameter this time is false. as you may remember. the last parameter says whenever the filesystem is a memory filesystem. so for storage ones. its false.

so this is it for the documentation.