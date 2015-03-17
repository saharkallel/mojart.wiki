## How to use our touls.

# Transformer tool

This tool consists in transforming an architectural constraint expressed in UML metamodel to an architectural constraint expressd in Java metamodel.
These two metamodels are presented in *Approach* page.

You can download this tool from :

https://drive.google.com/folderview?id=0B0TsJhR3av4BNGtNVEZIVl9iWHM&usp=sharing.

you should install eclipse, import the project and adjust the dependencies.(Right clic on the project, Build path, external libraries) the librairies are in the lib folder in the project.
Finally you run Translator.java.

In the package mappings, mapping.xml is the file when we define the correspondence betwwen UML and Java metamodels.


# Generation Code tool

Our tool is an executable Jar. This Jar contains the source code. It can be downloaded from source tab. It works on Linux and windows 7 OS.  

The Jar will be downloded in a mojart-read-only folder. To use it, you should 

1. Run the jar with command line : java -jar mojart-master/MOJaRT.jar
or double click in it (make sure that the double click launches the JDK and the .jar file is accessible in execution)

2. Click in the button "Generate Java". Our tool take as exmaple the Singleton pattern. Architecture constraint expressed in Java metamodel end defined by this pattern is:


`context Class inv: `
 
`self.method->exists(m:Method|m.name=self.name) `

`and `

`self.method ->select(m:Method|m.name=self.name->forall(m:Method| m.modifier=#private) `

`and  `

`self.field->exists(f:Field|f.modifier=#public and f.modifier=#static and`
`f.modifier=#final and f.type=self.name and f.value<>null).`


Here is a screenshot of the constraint and its abstract syntax tree (AST) after cliking on "Generate Java".

![](https://cloud.githubusercontent.com/assets/11457726/6689625/a63a23a6-ccbb-11e4-9a9d-d6df7890d765.png)

 3. Consult the file constraint.java generated in the same directory as the mojart-read-only to see the result of the code generation