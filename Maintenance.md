# To extend our tool to generate more architecture constraints into Java code.

To generate Java code from architecture constraints, we perform first to generate abstract syntax tree from the constraint. All types of AST nodes should have equivalent java classes in the source code of the tool.

Two cases can be presented:

## No new types of AST nodes

For example : reject, includes,..
1/ We go to _node.LName.java_. In the body of _collectionOperation(String typeOpe, Context context)_ we add a piece of code (if) like forall or select opeartions. In the _If_ box, we copy an existing _if_ and we adapts the code according to the type of node.
For example : reject , the code will be like this : 

`if(typeOpe.toLowerCase().equals("reject")) {`
			`int count = lo.getCountFor("resultReject");`
			`context.in("boolean resultReject" + count + " = reject" + count + "(" + lo.getName() + ", self);");`
			`methodName = "reject" + count;`
			`lo.setName("resultReject" + count);		`
			`lo.increment("resultReject");`
			`lo.setCollection(false);`
			`lo.setType("boolean");`
		`}`

2/ We go to _codegenerator.CollectionOperationMethod.java_. In the body of _CollectionOperationMethod()_, we add an _If_ like the others operations and we implement code to generate.

## New types of AST nodes

1/ For each missing AST node that are not leafs, we create in node package, a class called _typeNode_ (like _IntegerLiteral_), extends Gnode. Each class has a construnctor and a method _generate(Context context)_. Constructors body and _generate(..)_ methods are similar in all these new classes. Not forget to add an import of _import tudresden.ocl.parser.node.A+typeNode;_

For the leafs nodes, we create for each one in node package a class called _L+TypeNode_ (like _LInt_), each class have a constructor and generate method. In the body of _generate (Context context)_ method  we implement the code to generate and then we copy the piece of code from the _generate(..)_ method in the first added classes (not leafs). 

2/ we go to codegenerator.GTreeBuilder.java, we add for each added class (leaf or not) an _if_. Each class added for a node which is not a leaf, we make like this: 

`if(type.equals("A+_typeNode_")) {`
  `return new _typeNode_((A+_typeNode_)node, parent);   `
`}`

For the class added for the node which is a leaf, we make like this: 

`if(type.equals("T+_typeNode_")) {			`
`return new L+_typeNode_((T+_typeNode_)node, parent);   `
`}`