At first install Java SE 8.

Donwload the [repository zip](https://github.com/chibat/selva/archive/master.zip)
and unzip.
Execute the command following.
```
$ gradlew selva-example:run
```
Application server is started and Web browser is opened.

Also, Execute the command following.
This command make a executable jar.
```
$ gradlew selva-example:jar
$ java -Dfile.encoding=UTF-8 -jar selva-example/build/libs/selva-example-0.0.0.jar
```
If you use Windows, directory separator is `\`.