Welcome to the AnnotationProcEx wiki!

Debug APT code:

**Command line argument for running JVM** : -agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=9009

**For JDK 1.4.x ** : -Xdebug -Xrunjdwp:transport=dt_socket,server=y,suspend=n,address=9009

**For JDK 1.3.x and earlier** :
-Xnoagent -Djava.compiler=NONE -Xdebug -Xrunjdwp:transport=dt_socket,server=y,suspend=n,address=9009

![](http://www.javatronic.fr/resources/how_to_debug_an_annotation_processor/new_remote_configuration_mvnDebug.png)