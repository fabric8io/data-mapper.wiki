Building the project is necessary if you want to make a contribution or if you want to use a release prior to milestone 3 as none of the Maven artifacts are published to a public repository.

### Step 1 : Clone the project
Easiest way to grab the source is to clone the data-mapper repo directly:
```
> git clone https://github.com/fabric8io/data-mapper.git
```
If you are looking to contribute, you likely want to fork the repo into your GitHub account and clone that repository instead.

### Step 2 : Build it
As an end user, you don't need to build anything except the camel-transform component:
```
> cd data-mapper/camel/components/camel-transform
> git checkout -q 1.0.0.m2
> mvn clean install
```
If you want to hack at the source and/or make a contribution, then building at the top-level of the project is recommended instead of the above:
```
> cd data-mapper
> git checkout -q 1.0.0.m2
> mvn clean install
```