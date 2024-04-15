now that you know how to load and save filesystems. you should learn how to write files and directories to filesystems.

lets start with files. to write files. we use `await FS.writeFile("example.txt", "example")`. in the code we show. you can see there are two parameters. the first one is the path of the file. we currently use no directories so it will be in the root of the filesystem. and the second parameter is the content of the file. and as you can see. we are also using an object FS. The FS object will be the handler of your filesystem if you set it to that variable. we will use FS as the handler for these examples. to write to a file in a directory. use `await FS.writeFile("example/example.txt", "example")`. as you can see we have a path. now it will write to the directory example's file example.txt. you can stack directories. and to create a file. you also use the writefile function.

now lets start working with directories. to create a directory. we use `await FS.createDirectory("example")` here we create a directory called example on the root of the file systems. and as with files. we can also stack directories like `await FS.createDirectory("example/example2")`.

now the last part about writing operations. deleting files and directories.
to delete files and directories. we use `await FS.deleteFile("example.txt")`. and we can use paths also `await FS.deleteFile("example/example.txt")`. and way more directories will also work.

thats it about write operations.
