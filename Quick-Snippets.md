## Git

### Rebasing

- Minimize Conflict Resolution
Recommended: Make a different branch
The _default non-destructive_ conflict resolution strategy:

```
git rebase cti -s recursive -X theirs
```

Reference: https://stackoverflow.com/a/16826016/474377

### Undo git rebase

```
 git reset --hard ORIG_HEAD
```

Reference: https://stackoverflow.com/questions/134882/undoing-a-git-rebase




## Docker 

### Remove Image
```sh
docker rmi <image>
```

### Build and Run
```sh
docker build -t foo . && docker run -it foo
```

reference: https://stackoverflow.com/questions/45141402/dockerfilebuild-and-run


## MySQL
### MySQL Run Script

```sh
mysql -u root  < ./mysqlsetup.sql -p 
```
Reference: https://stackoverflow.com/questions/8940230/how-to-run-sql-script-in-mysql

### Markdown Image

```md
 ![](image.png) 
```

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


### Gitlab Merge Request	

```sh
#!/usr/bin/env bash

CIToken=
## See https://docs.gitlab.com/ee/user/profile/personal_access_tokens.html

 curl --header "Private-Token: ${CIToken}" https://scm.sapphirepri.com/api/v4/projects?search=BreatheMapperGateway
## look for name= {repoName}, example "BreatheMapperGateway"
## store corresponding "id" , example: 758

curl --header "Private-Token: ${CIToken}" https://scm.sapphirepri.com/api/v4/projects/758/merge_requests?scope=all&state=merged
## look for merge_commit_sha = {git rev-parse -1 commit-sha}
## store corresponding "iid", example : 10
## store corresponding "updated_at" -> approved date
## store corresponding "author"."name" -> author
## store corresponding "assignee"."name" -> approver

curl --header "Private-Token: ${CIToken}" https://scm.sapphirepri.com/api/v4/projects/758/merge_requests/10/commits
## List of commits from above merge request

curl --header "Private-Token: ${CIToken}" https://scm.sapphirepri.com/api/v4/projects/758/merge_requests/10/changes

## List of files and changes from above merge request
```

### String Split with All Delimiters	

```groovy
s.trim().split("[\\W]+") 
```

- https://stackoverflow.com/questions/5993779/use-string-split-with-multiple-delimiters

### UUID in Postgres	

```
ERROR: column "customer_id" is of type uuid but expression is of type bytea 
```

- https://stackoverflow.com/a/8237011/474377

- https://stackoverflow.com/questions/11284359/persisting-uuid-in-postgresql-using-jpa

```groovy
import org.hibernate.annotations.Type;
...
@Type(type="pg-uuid")
private java.util.UUID itemUuid;
```

- // https://mvnrepository.com/artifact/org.hibernate/hibernate-core
```groovy
compile group: 'org.hibernate', name: 'hibernate-core', version: '5.3.6.Final'
```



### SELECT postgres version	

```sql
SELECT version();
```
- https://stackoverflow.com/questions/13733719/which-version-of-postgresql-am-i-running

### Groovy ConvertAll	

```groovy
List<Integer> testCaseNumbers = new ArrayList<>();
report.testDetails.each {TestDetail t ->
    t.testCaseNumbers.addAll(t.testCaseNumbers)
}


List<RallyTestCase> response = rallyProvider.getTestCases(testCaseNumbers.collect{x->x.toString()})


//converts [1,2,3] -> ["1","2","3"]
```

### Run Specific Build	

```sh
gradlew -b <filenam> task
```

### Copy Byte Arrays	
- https://stackoverflow.com/questions/28456522/add-byte-array-to-another-byte-array-at-specific-position-java

```java
 byte[] bytes = mapper.writeValueAsBytes(everFloPeriodicLog);

 byte[] originalBytes = new byte[bytes.length + 4];        
 System.arraycopy(bytes, 0, originalBytes, 4, bytes.length);
     
```

### Stop gradle build upon test fail	

```groovy
test.afterTest { TestDescriptor td, TestResult tr ->
    if (tr.resultType == ResultType.FAILURE) {
        throw new Exception("$td failed")
    } 
} 
```

- https://stackoverflow.com/questions/41786063/stop-gradle-build-when-a-unit-test-fails

### Setup on System out	

```java
    private PrintStream sysOut;
    private final ByteArrayOutputStream outContent = new ByteArrayOutputStream();


    @Before
    public void setUpStreams() {
        sysOut = System.out;
        PrintStream contentOutputStream = new PrintStream(outContent)
        System.setOut( new PrintStream( new TeeOutputStream(sysOut, contentOutputStream)));

    }

    @After
    public void revertStreams() {
        System.setOut(sysOut);
    }


    @Test
  
    void test_(){


        ...

        Assert.assertTrue(outContent.toString().contains("<Message>"));


    }
```

### Git undo commit	

```sh
git reset --soft HEAD^
```


- https://stackoverflow.com/questions/927358/how-do-i-undo-the-most-recent-commits-in-git/34547846

### Find Process on Port	
```sh
sudo lsof -iTCP -sTCP:LISTEN -n -P
```
- https://stackoverflow.com/questions/4421633/who-is-listening-on-a-given-tcp-port-on-mac-os-x



