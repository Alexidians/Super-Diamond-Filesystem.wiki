Now that you know how to store files. you have to know how to read them.

reading files is one of the easiest things. to read files. we use `await FS.readFile("example.txt")`. reading files from directories also work. cause why wouldnt it. `await FS.readFile("example/example.txt")`. and also directories can be stacked. `await FS.readFile("example/example2/example.txt")`. this can also return a blob if a blob was stored. if you stored a file object. it will return a blob as it was converted.

this turns out to be one of the shortest documentations.