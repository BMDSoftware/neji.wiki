# Installation
Installing Neji is simple:

- Download the latest [distribution package](https://github.com/BMDSoftware/neji/releases/download/v2.0.0/neji-2.0.0.zip)
- Extract the compressed file
- Use `./neji.sh` to annotate documents
- Use `./nejiTrain.sh` to train new NER machine learning models

Please visit the documentation pages to use Neji as: [CLI](https://github.com/BMDSoftware/neji/wiki/CLI) and [SDK](https://github.com/BMDSoftware/neji/wiki/SDK).

# Maven
Neji can be included in your project as a Maven dependency.

Add the following **repository**:

```xml
<repository>
    <id>bioinformatics-all</id>
    <name>Bioinformatics Nexus (All)</name>
    <url>http://bioinformatics.ua.pt/maven/content/groups/public</url>
</repository>
```

Add the following **dependency**:

```xml
<dependency>
  <groupId>pt.ua.tm</groupId>
  <artifactId>neji</artifactId>
  <version>2.0</version>
</dependency>
```