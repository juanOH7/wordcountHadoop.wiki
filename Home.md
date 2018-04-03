# Wordcount en Hadoop!
## Preview del Dataset 
![Twitter](https://github.com/juanOH7/wordcountHadoop/blob/master/IMG/Screenshot%20from%202018-04-03%2008-40-27.png)
![ABC new](https://github.com/juanOH7/wordcountHadoop/blob/master/IMG/Screenshot%20from%202018-04-03%2008-41-42.png)
## Compilación y ejecución
### Crear clases
HADOOP_HOME com.sun.tools.javac.Main WordCount2.java
### Crear jar
HADOOP_HOME jar wc2.jar WordCount2 ./input ./output
### Ejecutar jar
HADOOP_HOME jar wc2.jar WordCount2 ./input ./output
## Preproceso
* ``next = br.readLine();``
* ``next = next.toLowerCase();``
* ``for (int i = 0; i < stopwords.size(); i++) {``
* `` next = next.replaceAll("\\b" + stopwords.get(i) + "\\b", "");``
* ``}``
* ``next = next.replaceAll("[^a-z-A-Z ]", "");``
## WordCount
![mapper](https://github.com/juanOH7/wordcountHadoop/blob/master/Screenshot%20from%202018-04-03%2009-29-01.png)
## Resultados
![Resultado](https://github.com/juanOH7/wordcountHadoop/blob/master/Screenshot%20from%202018-04-03%2009-35-50.png)


