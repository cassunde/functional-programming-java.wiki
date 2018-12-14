# Files

## How read files?
[File reference](https://github.com/cassunde/functional-programming-java/blob/master/src/main/java/br/com/cassunde/basic/good/file/Read.java)

To read file storage in `resource\peoples.txt` i use the classes follow:
- Path
- ClassLoader

### Path
*A Path represents a path that is hierarchical and composed of a sequence of directory and file name elements separated by a special separator or delimiter.*

The method `get(String)` receive the path absolute of file, the new class `java.nio.file.Files` have several methods to manger registers, in this example is used the `lines(path)` the method return a `Stream<>` where can we used `Lambda`