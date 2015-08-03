## Start from Canadensys theme

The first step is to start from the this theme by cloning it:
```bash
git clone git@github.com:WingLongitude/web-theme.git
```
Then, you should rename the folder `web-theme` to reflect your organization/project.

## Modify the build.xml file

The values of `groupId` and `artifactId` should be significant even if they won't be exposed publicly (unless you want to publish your artifacts to a public repository e.g. [Maven Central](http://central.sonatype.org/)).

Here is the example for Canadensys:
```xml
<groupId>net.canadensys</groupId>
<artifactId>canadensys-web-theme</artifactId>
<version>0.1</version>
```

If you do not plan to publish your artifacts to a public repository, you could also remove the `maven-gpg-plugin` section from your `pom.xml` file.
```xml
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-gpg-plugin</artifactId>
  ...
</plugin>
```
All other sections referring to Canadensys can be updated or removed (e.g. `<licenses>`, `<scm>`, `<developers>`).

## Create your theme

Freemarker (.ftl) tempaltes to modify:
 * src/main/webapp/decorators/include/header-div.ftl
 * src/main/webapp/decorators/include/footer.ftl

Language files to modify:
 * src/main/resources

Adding images:
 * Create a folder src/main/webapp/images
 * Refer to this image in any `.ftl` file using using `${rc.getContextUrl("/assets/images/myImage.jpg")}`

## Install your theme
You can now install your theme locally and use it a compatible project.

From your `web-theme` root folder:
```bash
mvn install
```