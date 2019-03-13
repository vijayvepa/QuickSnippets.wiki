# Gradle

## Accessing Buildscript ClassPath

```groovy
 project.buildscript.configurations.classpath
```

Reference: https://discuss.gradle.org/t/accessing-the-buildscript-classpath/5297/2

### Create a project in groovy test	
```groovy
Project project = ProjectBuilder.builder().build()
```
- https://docs.gradle.org/current/userguide/custom_plugins.html

### Write an input stream to file	

```groovy    
FileUtils.copyInputStreamToFile(initialStream, targetFile);
```
- https://www.baeldung.com/convert-input-stream-to-a-file

### Deserialize Generic	
```groovy
ObjectMapper mapper = new ObjectMapper();
JavaType type = mapper.getTypeFactory().constructParametrizedType(Data.class, Data.class, Parameter.class);
Data<Parameter> dataParam = mapper.readValue(jsonString,type)
```

- https://stackoverflow.com/questions/11664894/jackson-deserialize-using-generic-class


### Gradle Lines	

```groovy
multiline.eachLine { line, count ->
    if (count == 0) {
        println "line $count: $line"  // Output: line 0: Groovy is closely related to Java,
    }
}
```

- http://mrhaki.blogspot.com/2009/11/groovy-goodness-working-with-lines-in.html

### Check task pipeline	
```sh
./gradlew clean build publish -m
```
- http://mrhaki.blogspot.com/2014/11/gradle-goodness-check-task-dependencies.html

### Jackson Ignore Unknown Properties	

```groovy
new ObjectMapper()
  .configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false)
```

- https://www.baeldung.com/jackson-deserialize-json-unknown-properties

### Gradle Unzip File	
- https://docs.gradle.org/current/userguide/working_with_files.html#sec:unpacking_archives_example

```groovy
task unpackFiles(type: Copy) {
    from zipTree("src/resources/thirdPartyResources.zip")
    into "${buildDir}/resources"
}
```