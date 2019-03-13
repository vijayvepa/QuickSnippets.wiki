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



### Copy Byte Arrays	
- https://stackoverflow.com/questions/28456522/add-byte-array-to-another-byte-array-at-specific-position-java

```java
 byte[] bytes = mapper.writeValueAsBytes(everFloPeriodicLog);

 byte[] originalBytes = new byte[bytes.length + 4];        
 System.arraycopy(bytes, 0, originalBytes, 4, bytes.length);
     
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



