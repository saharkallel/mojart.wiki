# Details the steps of our approach

# Introduction

## Architecture Constraints

Architecture constraints are specifications of invariants that are
checked by analyzing architecture descriptions. They are specifications where architecture descriptions, and not object states, are
analyzed. They define invariants imposed by the choice of
a particular design principle, architectural style or pattern. They are expressed in UML metamodel which is presented below:

![](https://cloud.githubusercontent.com/assets/11457726/6689531/f56a9240-ccba-11e4-95bb-9ac707d3327d.png)

## Constraints Refinement

The refinement mechanism is used whenever some abstractions in the UML
metamodel do not have an equivalence in the JAVA language.

## Constraints Transformation

we transform the OCL constraint specified on the UML metamodel into an OCL constraint specified on the Java metamodel. For that we need to use Java metaodel (See link below)

![](https://cloud.githubusercontent.com/assets/11457726/6689530/f568985a-ccba-11e4-9a7f-76b0604e4458.png)

The transformation is performed by declarative mappings : correspondence of metaclasse, role and navigations between UML and Java metamodel.

## Constraints Generation code

The metaprogram generated from OCL constraints expressed in Java metamodel use the introspection mechanism.

The code generation is based on defined rules. These rules are detailed in the article Automatic Translation of OCL Meta-Level Constraints into Java Meta-programs: Towards Checking Architecture Constraints on OO Code.