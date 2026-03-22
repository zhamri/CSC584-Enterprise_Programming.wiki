# Problem
```
http://localhost:8080/CSC584_Enterprise_Programming_war_exploded/hello
```
The endpoint is too long. Why `_war_exploded` appears?
- It is NOT from Tomcat
- It is from IntelliJ IDEA deployment configuration

### How to remove `_war_exploded`?
----

## Option 1: Rename context path (EASIEST)
Go to:
```
Run → Edit Configurations → Tomcat → Deployment
```
You will see:
```
Application context:
/CSC584_Enterprise_Programming_war_exploded
```
Change it to:
```
/
```
or:
```
/csc584
```
Then URL becomes (refer example of `servlet`:
```
http://localhost:8080/csc584/hello
```

## Option 2: Rename artifact
Go to:
```
Project Structure → Artifacts
```
Rename:
```
CSC584_Enterprise_Programming:war exploded
```
to:
```
myapp
```
Then URL becomes:
```
http://localhost:8080/myapp/hello
```