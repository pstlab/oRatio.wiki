This section describes the RIDDLE (for oRatIo Domain Definition LanguagE) domain description language which is used by oRatio for representing physical domains. Compared to previous versions of the language (e.g. [Cesta and Oddi, 1996a](https://www.researchgate.net/publication/228818262_DDL_1_A_formal_description_of_a_constraint_representation_language_for_physical_domains)), the current proposal introduces a pure object-oriented approach to the definition of timeline-based domains and problem definitions and, therefore, to allow an higher decomposition of the domain model and an increase of modularity with a consequent reduction of the the overall complexity at design phase. Furthermore, thanks to the object-oriented approach, UML modeling features can be naturally exploited to enhance the design phase. In addition, aspects related to first order logic are further made explicit, allowing a uniform representation of planning and scheduling concepts. Finally, although the language is based on a multi-sorted first order logic core, from which the object-oriented approach comes, it has been designed for allowing extensibility and is, hence, agnostic of complex types such as state-variables or resources.

Overall, the language is structured so that input problems can be decomposed in different _compilation units_ (i.e. several files) which can possibly interact each other. Each compilation unit can contain, in general, several declarations of different types and/or several statements. Such units are given to the solver in different sorted _groups_ (i.e. a list of lists of files). Furthermore, these groups can be sent to solver at different times so as to provide plan adaptation features. Although not strictly required, it is common practice to separate the type declarations from the statements in different units (e.g. a first unit for type declarations and a second unit for statements, so as to resemble classical planning problems). Furthermore, type declarations can be spread on different units so as to improve model decomposition. In this regard, we tried to facilitate the definition of the domains by internally implementing forward declaration. Specifically, types, methods and predicates can be used before of being declared, under the obvious assumption that these types (methods and predicates) are defined sooner or later within the same group of units within which the type (method or predicate) is used (or, alternatively, in a group previously send to the solver). On the contrary, both for defining problem instances and for defining rules' body, statements are always executed sequentially. It is, therefore, not allowed, for example, to use a variable which has not been previously declared.

[[/images/compilation_units.png|Compilation Units]]

To sum up, the suggested methodology, as summarized in the above figure, consists in providing to the solver a set of compilation units containing the definition of types, methods and predicates, so as to inform the solver of the domain model within which it will have to reason. At a later time, a new compilation unit is provided to the solver containing the statements relative to the declaration of the instances, the facts and the goals. At this point, if a solution to the proposed problem exists, the solver will be able to find it and will return `true`, if not, it and will return `false`. Finally, if needed, the solution can be adapted, several times, by providing further compilation units.

# An Object-Oriented Language

As introduced in previous chapters, the basic core of the architecture provides an object-oriented virtual environment for the definition of objects and constraints among them. Every object in the environment is an instance of a specific _type_. There is, as will be further clear soon, an important distinction between _primitive types_ (i.e. bools, ints, reals, enums and strings) and user defined _complex types_ (e.g. rovers, trucks, locations, etc.). Before going further, however, it is worth to introduce some naming conventions.

## Identifiers

The names of variables, constants, methods, predicates, as well as types and objects, are called _identifiers_. A valid identifier for our domain description language is a sequence of one or more letters, digits, or underscore characters (`_`). Spaces, punctuation marks, and symbols cannot be part of an identifier. In addition, identifiers shall always begin either with a letter or with an underline character (`_`).

The domain description language uses a number of keywords to identify operations and data descriptions; therefore, identifiers created by a domain modeler cannot match these keywords. The standard reserved keywords that cannot be used as identifiers are:

`bool`, `class`, `enum`, `fact`, `false`, `goal`, `new`, `or`, `predicate`, `real`, `return`, `string`, `this`, `true`, `typedef`, `void`

It is worth to notice that the domain description language is a ``case sensitive'' language. This means that an identifier written in capital letters is not equivalent to another one with the same name but written in small letters. For example, the variable names `MAX` and `max` will be considered as separate identifiers. Here are some examples of identifiers:

```
i
MAX
max
first_name
_second_name
```

## Primitive types

The domain description language is a strongly-typed language therefore it requires every variable to be declared with its type before its first use. The resolving framework needs to have precise information about the type of the variable we want to define. If we want to represent a number, for example, the framework needs to know that the declared variable represents a number and, furthermore, needs to know the specific type of the number (i.e. either an integer or a real).

The simplest way for declaring and instantiating a variable is through the syntax `<type> <id>` that declares a variable of type `<type>` and identifier `<id>`. If declaring more than one variable of the same type, they can all be declared in a single statement by separating their identifiers with commas. Once declared, the variables can be used within the rest of their scope in the program. Unless explicitly specified, the variable will assume a default initial domain which is based on the type of the variable. It is worth to note that, unlike an ordinary programming language, like Java or C++, rather than assuming a value, variables assume a domain of values, therefore the semantic is similar to the variables of a constraint network.

The domain description language provides a set of primitive types that allow us to define basic types of variables. Primitive types for our domain description language are: `bool`, `int`, `real`, `string`, `typedef` and `enum`.

**bool** The boolean type is the simplest type provided by the domain description language. Booleans are used to represent boolean states (i.e. `true` and `false`). Unless explicitly specified, a boolean variable will assume possible values within the set `{true, false}`. This means that the allowed values of the variable is decided by the solver according to the current constraints. For example, in the limit case in which no constraint insists on the variable, the domain of the variable will be maintained equal to the set `{true, false}`.

**int** The integer type is used to represent the set of integers, so to speak "without comma", positive and negative (e.g. `1`, `2`, `43`, `-89`, `4324`). The internal representation format of integers (i.e. 16 bits, 32 bits, arbitrary-precision, etc.) is dependent on the implementation of the framework and is beyond the description of the language. Unless explicitly specified, an integer variable will assume possible values within the bounds `[-inf, +inf]`. Similar to the boolean variables, the allowed values of integer variables is decided by the solver according to the current constraints.

**real** The real type is used to represent the set of reals, so to speak "with comma", positive and negative (e.g. `2.7`, `-3.14`, `15.3`). Similarly to the integers, the internal representation format of reals (i.e. 16 bits, 32 bits, arbitrary-precision, etc.) is dependent on the implementation of the framework and is beyond the description of the language. Unless explicitly specified, a real variable will assume possible values within the bounds `[-inf, +inf]`. This means, again, that the allowed values of the variable is decided by the solver according to the current constraints.

**string** In order to represent texts, the domain description language provides the string type. Unless explicitly specified, a string variable will assume the empty string value (i.e. "").

**typedef** The purpose of typedef is to assign alternative names to existing primitive types and possibly to redefine them. This allows us, for example, to define a primitive type called "Angle" which might be a real whose allowed values are within the bounds `[0, 360]`. In general, typedefs are utility constructs that allow the definition of more synthetic code. Indeed, the same behavior can be achieved by defining primitive type variables and imposing constraint on it.

**enum** When defining an enumerated type variable, it is assigned a set of constants called _enumeration set_. The variable can assume any of the constants of the enumeration set. Unless explicitly specified, an enum variable will assume possible values within the constants of the enumeration set. This means that the allowed values of the variable is decided by the solver according to the current constraints, yet will contain some (or all) of the constants of the enumeration set.

The following code snippet shows the definition of some primitive type variables:

```
//Primitives with (default) initial domains
int x0;    // an int variable x0 with initial domain [-inf +inf]
real x1;   // a real variable x1 with initial domain [-inf +inf]
bool x2;   // a bool variable x2 with initial domain {true, false}

// Enumerative custom type
enum Speed {"High", "Medium", "Low"};
// a variable x3 with possible values {"High", "Medium", "Low"}
Speed x3;

// Custom type definitions
typedef int [0, 360] Angle;
Angle x4; // an Angle (int) variable x7 with initial domain [0, 360]
```

Specifically, the first row defines an integer variable `x0` with initial domain `[-inf +inf]`. Follows the definition of a real variable `x1` with initial domain `[-inf +inf]` and a boolean variable `x2` with initial domain `{true, false}`. An enum type, called `Speed`, is defined for allowing the creation variables representing the speed as, for example, the `x3` variable, whose initial domain is the set `{High, Medium, Low}`. Finally, a typedef called `Angle` is defined as an integer whose initial domain is within bounds `[0, 360]`. The code snippet is closed with the definition of an `x4` variable of type `Angle`. Since none of these variables is subject to any constraint, their domain, at the end of the execution of the code snippet, will remain untouched.

## Operators

Once introduced to variables and constants, we can begin to operate with them by using \emph{operators}. We use operators to impose constraints on declared variables. The complete list of operators is described in the following.

**Assignment operator (`=`)** The assignment operator assigns a value to a variable. For example

```
x = 5;
y = [0, 20];
```

assigns the value 5 to the variable `x` and the domain `[0, 20]` to the variable `y`. The assignment operation always takes place from right to left, and never the other way around. For example

```
x = y;
```

assigns the value `y` to variable `x`. The value of `x`, at the moment this statement is executed, is lost and replaced by `y`.

It is worth noticing that we are assigning `y` to `x` therefore, if `y` changes at a later moment, it will reflect on the value taken by `x` and the other way around. Variables `x` and `y` will represent exactly the same object after this assignment statement is executed.

The assignment operator can be used, also, during variable declaration for assigning to variables an initial domain through the syntax `<type> <id> = <expr>`.

**Arithmetic operators ( `+`, `-`, `*`, `/` )** Operations of addition, subtraction, multiplication and division correspond literally to their respective mathematical operators. The semantic, however, is taken by interval arithmetic. Specifically, arithmetic operations are defined as:

 * -[x<sub>0</sub>, x<sub>1</sub>] = [ - x<sub>1</sub>, - x<sub>0</sub>]
 * [x<sub>0</sub>, x<sub>1</sub>] + [y<sub>0</sub>, y<sub>1</sub>] = [x<sub>0</sub> + y<sub>0</sub>, x<sub>1</sub> + y<sub>1</sub>]
 * [x<sub>0</sub>, x<sub>1</sub>] - [y<sub>0</sub>, y<sub>1</sub>] = [x<sub>0</sub> - y<sub>0</sub>, x<sub>1</sub> - y<sub>1</sub>]
 * [x<sub>0</sub>, x<sub>1</sub>] * [y<sub>0</sub>, y<sub>1</sub>] = [min(x<sub>0</sub> * y<sub>0</sub>, x<sub>0</sub> * y<sub>1</sub>, x<sub>1</sub> * y<sub>0</sub>, x<sub>1</sub> * y<sub>1</sub>), max(x<sub>0</sub> * y<sub>0</sub>, x<sub>0</sub> * y<sub>1</sub>, x<sub>1</sub> * y<sub>0</sub>, x<sub>1</sub> * y<sub>1</sub>)]
 * [x<sub>0</sub>, x<sub>1</sub>] / [y<sub>0</sub>, y<sub>1</sub>] = [min(x<sub>0</sub> / y<sub>0</sub>, x<sub>0</sub> / y<sub>1</sub>, x<sub>1</sub> / y<sub>0</sub>, x<sub>1</sub> / y<sub>1</sub>), max(x<sub>0</sub> / y<sub>0</sub>, x<sub>0</sub> / y<sub>1</sub>, x<sub>1</sub> / y<sub>0</sub>, x<sub>1</sub> / y<sub>1</sub>)]

For example:

```
x = 5 + y;
```

assigns to the variable `x` the expression `5 + y`. Suppose the domain of variable `y` is `[10, 20]`, the domain of variable `x` will be `[15, 25]` after the execution of the statement.

It is worth noticing that, similar to what happens for the simple assignment case, we are assigning the expression `5 + y` to `x` therefore, if `y` changes at a later moment, it will reflect on the value taken by `x` and the other way around. Specifically, the variable `x` and the expression `5 + y` will represent exactly the same object after this assignment statement is executed. As a consequence, if the domain of `y` becomes, for example, `[15, 20]`, the domain of `x` will become `[20, 25]`. The value of `x`, at the moment this statement is executed, is lost and replaced by the expression `5 + y`.

**Relational and comparison operators ( `==`, `!=`, `<`, `>`, `<=`, `<=`)** Two expressions can be compared using relational and equality operators to know, for example, if two values are equal or if one is greater than the other. The result of such an operation is a boolean variable representing the validity of the relation.

Be careful! The assignment operator (operator `=`, with one equal sign) is not the same as the equality comparison operator (operator `==`, with two equal signs); the first one (`=`) assigns the expression on the right-hand to the variable on its left, while the other (`==`) compares whether the values on both sides of the operator are equal. Consider the following code snippet:

```
x = 5;       // assigns 5 to x
x = 7;       // assigns 7 to x
x == 7;      // compares x with 7 returning true
x == 5;      // compares x with 5 returning false
x == [6, 8]; // compares x with [6, 8] returning {true, false}
```

The first statement assigns value 5 to variable `x`. The second statement assigns value 7 to variable `x`. The third statement compares the variable `x` with the value 7 returning a boolean constant `true`. The fourth statement compares the variable `x` with the value 5 returning a boolean constant `false`. Finally, the fifth statement compares the variable `x` with the domain `[6, 8]` returning a boolean variable with domain `{true, false}`.

**Logical operators ( `!`, `&`, `|`, `^` )** Logical operators return boolean variables representing the validity of the operator. To begin, the operator `!` is the domain description language operator for the Boolean operation NOT. It has only one operand, to its right, and inverts it, producing false if its operand is true, and true if its operand is false. Basically, it returns the opposite Boolean value of evaluating its operand. The logical operators `&`, `|` and `^` are used when evaluating two (or more) expressions to obtain a single relational result. Specifically, the operator `&` corresponds to the Boolean logical operation AND, which yields true if both (all of) its operands are true, and false otherwise. The operator `|` corresponds to the Boolean logical operation OR, which yields true if any of its operands is true, thus being false only when both (all of) its operands are false. Finally, the operator `^` corresponds to the Boolean logical operation EXACT-ONE, which yields true if exactly one of its operands is true, thus being false all of its operands are false ore more than one is true.

**Assertions** An _assertion_ is a statement that a boolean expression must be `true`. To assert a boolean expression it is enough to specify the boolean expression as a statement. Notice that enforcing a boolean expression to be `true` (or, more generally, to `false`), can result in the updating of the values of the involved variables through constraint propagation. Suppose, for example, we execute the following snippet:

```
int x = [0, 10];
int y = [10, 20];
bool x_eq_y = x == y;

// Assertion: x_eq_y must be equal to true
x_eq_y;
```

In the above example we are creating an integer variable `x` having domain `[0, 10]`, an integer variable `y` having domain `[10, 20]`, and a boolean variable `x_eq_y` having domain `{true, false}`. With the execution of the assertion represented by the fourth statement, however, the value of the variable `x_eq_y` is constrained to be equal to `true`. This, in turn, results in forcing the constraint `x == y` to be equal to `true` which, in turn, results in assigning to both variables `x` and `y` the value 10 (i.e. the only allowed value that makes the two variables equal).

What happens now if we provide an infeasible problem? Suppose, for example, we provide the following code:

```
int x = [0, 10];
int y = [20, 30];
x == y;
```

The third statement _asserts_ that the constraint `x == y` must be `true`, however the initial domains of the variables `x` and `y` do not allow the constraint to be satisfied. When these situations occur, we say that we have an _inconsistency_. The solver detects the inconsistency and returns `false`. The domains of the variables, after an inconsistency has been detected, are no more valid.

In conclusion, it is worth to notice that the combined use of operators allows to obtain quite complex behaviors. As an example, consider the following code snippet:

```
// assert linear relations
x0 - x1 > x2 * 3;
x0 != x1;

// assert nonlinear relations
x0 == x2 * x3;

// assert conjunction of relations
x0 + x1 < 2 * x2 & x0 == x2 * x3 & x0 != x4;

// assert disjunction of relations
x0 < 10 | x0 > 100;
```

## Complex types

A _complex data type_ (a.k.a. _composite data type_ or _compound data type_) is any data type which can be constructed using the language's primitive data types and other complex types. Roughly speaking, a complex type is a group of data elements grouped together under one name. These data elements, known as members, can have different, either primitive or complex, types.

The best way for defining new types is by means of the `class` keyword. Classes define data types and allow the creation of objects according to characteristics defined inside the class itself. In addition, classes allow fields of any type as well as methods and constructors with any kind of arguments. Classes can be declared in our domain description language using the following syntax:

```
class type_name {
  member_type1 member_name1;
  member_type2 member_name2;
  member_type3 member_name3;
  .
  .
}
```

In order to allow an initialization of the member variables of the type, classes can include a special function called its _constructor_, which is automatically called whenever a new object of the class is created. This constructor function is declared just like a regular member function, but with a name that matches the class name and without any return type. Furthermore, when a constructor is used to initialize other members, these other members can be initialized directly, without resorting to statements in its body. This is done by inserting, before the constructor's body, a colon (`:`) and a list of initializations for class members. All types have at least one constructor. If a type does not explicitly declare any, the solver automatically provides a no-argument constructor, called the _default constructor_.

The following code, for example, defines a new data type (or class) called `Block` containing an `int` field named `id`.

```
class Block {

  int id;

  Block(int id) : id(id) {}
}

Block b0 = new Block(0);
Block b1 = new Block(1), b2 = new Block(2);
```

The declared type `Block` is then used for instantiating three objects (variables) called `b0`, `b1` and `b2`. Note how, for creating a new instance of a complex type, the `new` operator is used. Specifically, the `new` operator instantiates a class and, also, invokes the object constructor, returning a reference to the newly created object. Notice that the reference returned by the `new` operator does not have, necessarily, to be assigned to a variable. Indeed, it can also be used directly in an expression.

It is important to clearly differentiate between what is the type name (`Block`), and what is an object of this type (`b0`, `b1` and `b2`). As can be noted by the above example, many objects (such as `b0`, `b1` and `b2`) can be declared from a single type (`Block`).

## Type inheritance

Inheritance allows us to define a class in terms of other classes. When creating a class, instead of writing completely new fields and methods, the modeler can designate that the new class should inherit the members of existing classes. Similarly to object oriented programming, we call the existing classes the _base_ classes, while the new class is referred to as the \emph{derived} class. The idea of inheritance implements the **is a** relationship. For example, mammal IS-A animal, dog IS-A mammal hence dog IS-A animal as well and so on. For example, through the code

```
class HeavyBlock : Block {

  real weight;

  HeavyBlock(int id, real weight) : Block(id), weight(weight) {}
}
```

we create a derived type `HeavyBlock` which _inherits_ from the base type `Block`. Since an `HeavyBlock` _is-a_ `Block`, all instances of `HeavyBlock` will have a `weight` field of type `real` as well as an `id` field of type `int` which, we say, is inherited from base type `Block`.

Notice that a derived type must explicitly call a constructor of the base class from which inherits. This explicit call, however, can be omitted in the case the base class has a default constructor.

A class may inherit from more than one class by simply specifying more base classes, separated by commas, in the list of a class's base classes (i.e. after the colon). Unless the base classes have a default constructor, the derived class must explicitly call a constructor of each of the base classes.

### Existentially scoped variables

Existential quantification is a type of quantifier which can be interpreted as "there exists", "there is at least one", or "for some". Specifically, the domain description language allows the modeler to retrieve a specific instance of a given type which meets certain requirements. Creating an existentially scoped variable can be done, simply, by indicating the type of the possible instances and an identifier for representing the desired instance. For example:

```
Block b;
```

searches for a block `b` among all the instances of type `Block`. In other words, it creates an object variable, called `b`, whose allowed values are all the instances of type `Block`. Notice that, since `HeavyBlock` is actually a `Block`, the allowed values for the variable `b` will include, also, all the instances of `HeavyBlock`. It is worth to note that, in case no instances exist, the domain of the variable `b` will be empty and the solver will return `false` (or, if possible, will backtrack).

The desired requirements are expressed by means of constraints. Consider, for example, the following code:

```
Block b;
b.id <= 10;
```

In this case the assertion will limit the domain of `b` to all the instances of `Block` whose `id` is lower or equal that `10`.

It is worth to note that it is possible to use comparison operators on existentially scoped variables. For example

```
b != b1;
```

removes the instance represented by `b1` from the allowed values of the variable `b`.

## Defining predicates

As mentioned in Section \ref{sec:beyond}, the solver reasons in terms of first-order Horn clauses therefore each predicate is associated to a rule that must be complied with in order for the atom, unifying with the head of the rule, to be valid. Consequently, the language has been designed to define both predicates and rules together. Specifically, predicates (and rules) are defined through the following syntax:

```
predicate <id> (<type> <id>, <type> <id>, ...) {
  <rule body>
}
```

in which is represented the identifier of the predicate, a typed list of arguments, and the body of the rule. Suppose, for example, we are interested in representing the location of an agent, we might use the following rule:

```
predicate At (Location l) {
}
```

The arguments of the predicates are considered as existentially quantified variables within the body of the rule which might contain constraints on them and/or on other variables. Specifically, the body of the rule contains a list of statement which is executed for each atomic formula that does not unify. Suppose, for example, we want to express the fact that our agent cannot go on a location outside of the first quadrant of the Cartesian space, we might use the following rule:

```
predicate At(Location l) {
  l.x >= 0;
  l.y >= 0;
}
```

In some cases, it might be useful to see the body of a rule as the preconditions that must be respected in order for the atomic formula to be valid. The above example can be therefore rephrased as: in order for a robot for being at a given location, the location must be within the first quadrant of the Cartesian space.

Taking advantage of the similarity that a predicate (with its arguments) has a with complex type (with its members) the domain description language gives to the modeler the possibility to define inheritance among predicates, just as is the case of complex types. Just note that the body of the base rules will be executed before the body of the derived rule. The syntax for predicate inheritance is similar to the syntax used for type inheritance.

```
predicate LimitedAt() : At {
  l.x <= 10;
  l.y <= 10;
}
```

Predicates can be also defined within complex types. Each predicate defined within a class has an implicit parameter called `tau`, representing the &tau; variable of the corresponding atoms, of the same type within which the predicate has been defined. As an example, the following code defines a predicate `At` with an argument named `l` of type `Location` and an implicit argument named `tau` of type `Robot`. The associated rule enforces that a robot cannot go on a location outside of the first quadrant of the Cartesian space.

```
class Robot {

  predicate At(Location l) {
    l.x >= 0;
    l.y >= 0;
  }
}
```

A similar result can be achieved by defining a predicate through

```
predicate At(Robot tau, Location l) {
  l.x >= 0;
  l.y >= 0;
}
```

The language does not allow the definition of predicates having the same identifier within the same class. We will see soon how disjunctions can be explicitly defined within the body of the rules.

## Representing facts and goals

Once defined predicates and rules, we can now show how to describe facts and goals for our problems. Still following the object-oriented paradigm, we consider facts and goals as objects and, as such, we will create them through the `new` operator. However, since, unlike other languages, we have no means to distinguish facts and goals, we have to distinguish them explicitly through the keywords `fact` and `goal` as a prefix of the identifier. Suppose, for example, we want to express the fact that our agent is at some location, we might use the following statement:

```
fact at_0 = new At();
```

We can now address the arguments of the fact just as if they are members of the object represented by `at_0`. So we can, for example, put constraints on the coordinates of the locations.

```
at_0.l.x <= 10;
```

It is worth to note that creating a fact or a goal will, unless specified, create existentially scoped variables for each of its arguments. As a result, the same rule valid for existentially scoped variables, stating that at least one instance of the type must have been previously created, applies also to the creation of facts and goals. Executing the previous example, without previously creating instances of locations, would result in an inconsistent problem and, therefore, the solver would have returned $\bot$.

A convenient method to avoid the creation of existentially scoped variables is to explicitly state the allowed values for an argument. This can be achieved by making use of the syntax `<id>:<expr>`, where `<id>` represents the identifier of an argument and `<expr>` is an expression, within the parenthesis of the new fact or goal. For example

```
Location l0 = new Location();
fact at_0 = new At(l:l0);
```

creates a new location `l0` and a new fact `at_0` whose parameter `l` assumes the value `l0`;

In order to better understand, let us consider a complete example:

```
// we define a Location class
class Location {

  real x;
  real y;

  Location(real x, real y) : x(x), y(y) {}
}

// we define a predicate At
predicate At(Location l) {
  l.x >= 0;
  l.y >= 0;
}

// we create three instances of location
Location l0 = new Location(0, 0);
Location l1 = new Location(1, 1);
Location l2 = new Location(2, 2);

// we create an At fact
fact at_0 = new At();

// we add some constraints on the fact
at_0.l.x <= 1;
at_0.l != l0;

// we create an At goal specifying its l parameter
goal at_1 = new At(l:l2);
```

It is worth to note that both facts and goals can be created within the body of a rule. This allows us to define subgoals for the reasoning process. Suppose, for example, we want to express the fact that "All men are mortal", we might use the following rule:

```
predicate Mortal (Thing x) {
  goal m = new Man(x:x);
}
```

The creation of scoped formulas (i.e. formulas with a `tau` parameter), either facts or goals, follows a similar syntax. However it is required that the scope is explicitly specified. This can be achieved through the following syntax:

```
[fact | goal] <id> = new <qualified_id>.<id>(<id>:<expr>, <id>:<expr>, ...);
```

where `<qualified_id>` identifies the scope. The following code, for example, creates two robots and two facts having a different values for their respective `tau` parameters.

```
Robot r0 = new Robot();
Robot r1 = new Robot();

fact f0 = new r0.At(l:l0);
fact f1 = new r1.At(l:l1);
```

Note that the `tau` argument of the fact `f0` is constituted by an object variable whose domain contains the sole robot `r0`. Similarly, the `tau` argument of the fact `f1` is constituted by an object variable whose domain contains the sole robot `r1`.

It is worth to notice that nothing prevents to create facts and goals having existentially scoped variables as `tau` argument. As an example

```
Robot r0 = new Robot();
Robot r1 = new Robot();

// we create the existential variable
Robot r;

goal g = new r.At(l:l0);
```

creates a goal `g` whose `tau` has, as allowed values, the two robots `r0` and `r1` (i.e. its allowed values is constituted by the set `{r0, r1}`). This syntax allows the possibility to leave to the solver the responsibility to decide which robot should achieve the `l0` goal.

Finally, in case facts and goals are created within a rule, their scope is inherited from the rule. Suppose, for example, the following rule stating that, in order for a given robot to stay at a given location, the robot must go to that location, the scope of the $gt$ goal will be the same of the one that required the application of the rule. Similarly to the above example, the following code leaves to the solver the responsibility to decide which robot should achieve the `l0` goal however, whatever the chosen robot, the same robot will also require to go to the same location.

```
class Robot {

  predicate At(Location l) {
    goal gt = new GoTo(l:l);
  }
}

Robot r0 = new Robot();
Robot r1 = new Robot();
Robot r;

goal g = new r.At(l:l0);
```

## Disjunctions and preferences

Disjunctions constitute a tool offered by the language to express the fact that the solver has to take a choice. As already mentioned above, the language does not allow the possibility to define predicates having the same name, so, how can we define disjunctions? The language offers the possibility to define disjunctions through the `or` operator. Specifically, the syntax used for expressing disjunctions is the following:

```
{
  .
  .
} or {
  .
  .
} or ...
```

Whenever the solver encounters a disjunction construct, it non-deterministically creates a branch in the search three and executes, within each child, the code contained within each block of code (a.k.a. _disjunct_). It is worth noting that disjunctions can appear both in problems and within rules.

Suppose we want a rule stating that, for an agent to be at a given location, it is required either to drive to that location or to fly to the same location. We might express this disjunction within a predicate using, for example, the following code:

```
predicate At(Location l) {
  {
    goal d = new DriveTo(l:l);
  } or {
    goal f = new FlyTo(l:l);
  }
}
```

In case it is needed, it is possible to nest multiple disjunctions one inside the other. In other words, nothing prevents to define a disjunction within another disjunction.

Additionally, in order to express preferences, it is possible to assign a cost to disjuncts. Specifically, since the solver receives a penalty for each executed disjunct, it is possible to control the search so as to achieve plans having desired, yet not necessarily possible, characteristics. Costs can be expressed by adding a numeric expression, in square brackets, at the end of the corresponding disjunct. Notice that, in case the cost is not explicitly expressed, a default unitary cost is assigned. Suppose, like in the previous example, we want to state the fact that, for an agent to be at a given location, it is required either to drive to that location or to fly to the same location. However, since driving is cheaper than flying, the former is preferable to the latter. This can be expressed by means of the following code:

```
predicate At(Location l) {
  {
    goal d = new DriveTo(l:l);
  } [5] or {
    goal f = new FlyTo(l:l);
  } [200]
}
```

which give to the solver a penalty of `5`, for choosing driving, and a penalty of `200` for choosing flying.

## Representing Timelines

The presented basic core is, probably, expressive enough to represent any problem we are interested in (and, given the undecidability of the theory, even some problems in which we are not interested in). It is worth to notice, in this regard, that nothing prevents to use numeric variables as predicate arguments. It might be cumbersome, however, to represent some specific problems for which we have specialized resolution procedures. This introduces, also, some issues related to the efficiency which, probably, would be affected if not using such specialized algorithms.

To this purpose, as already mentioned, it has been introduced a procedure for verifying the consistency of the objects that appear as allowed values for all the `tau` variables of all the atomic formulas. Such consistency check allows the introduction of further constraints (or, more in general, decision points) that will be automatically taken into account by the resolution algorithm. The key point consists in calling different consistency check procedures according to the type of the `tau` variable.

Note that this does not affect the structure of the language in any way. In particular, the language does not require any changes in case the addition of additional features is demanded. The basic core (and the solver, as well) will remain agnostic of the consistency checking functions, implementing specialized algorithms, provided by possible (future) extension modules. To demonstrate the effectiveness of this approach, however, it will be shown how it applies to the case of the timelines and, specifically, to the most used of them. Specifically, each of the following timeline has its own specific behavior therefore, in order to provide its specialized algorithm, each of these timeline is implemented as a type in a native language (e.g. Java or C++).

First of all, any timeline-based planning problem requires the introduction of two numeric variables which will become always accessible by any code block. Furthermore, two predicates will be introduced for representing temporal impulses and temporal intervals. In all, before the definition of any timeline-based planning problem the following code is sent to the solver:

```
predicate ImpulsivePredicate(real at) {
  at >= origin;
  at <= horizon;
}

predicate IntervalPredicate(real start, real end, real duration) {
  start >= origin;
  end <= horizon;
  duration == end - start;
  duration >= 0;
}

real origin;
real horizon;
origin >= 0;
horizon >= origin;
```

This will allow us to define some standard behaviors for all the timelines. In particular, this will allow us to easily express temporally scoped assertions. The following sections describe, from a language point of view, how to use some of the timelines.

### State-variables

The first timeline that will be presented is the state-variable. The semantic of a state variable is that, for each time instant, the timeline can assume only one value. In order to define a state-variable it is sufficient to define a new derived type whose base type is a `StateVariable`. All instances of the derived type will be, consequently, state-variables. Similarly, the predicates defined within the new type will be considered as predicates of a state-variable. This allows the modeler to define predicates and rules for the state-variables at domain definition phase. As an example, the following code creates a type `Robot` which is a `StateVariable`.

```
class Robot : StateVariable {
}
```

Every predicate associated to a state-variable implicitly inherit from the `IntervalPredicate`, therefore there is no need to define `start`, `end` and `duration` arguments. Furthermore, applying a rule on a derived predicate will result in the application of the `IntervalPredicate` rule.

As an example, the following code

```
class Robot : StateVariable {

  predicate At(Location l) {
    duration >= 1;
    goal gt = new GoingTo(l:l, end:start);
  }

  predicate GoingTo(Location l) {
    duration >= 10;
    goal at = new At(end:start);
  }
}
```

defines a `Robot`, which is a `StateVariable`, which can navigate between locations. A possible problem can be

```
Location l0 = new Location(0, 0);
Location l1 = new Location(1, 1);
Location l2 = new Location(2, 2);

Robot r = new Robot();

fact at_0 = new r.At(l:l0, start:origin);
at_0.duration >= 1;

goal at_1 = new r.At(l:l2);
```

Notice that the goal `at_1` cannot unify with the fact `at_0` because of the different locations. Calling the consistency check procedure at this stage would put a constraint between the goal `at_1` and the fact `at_0` (namely, `at_1.start >= at_0.end`) in order to avoid the overlapping of different values in time, as required by the specific behavior of a state variable. At this stage, in order to achieve the goal `at_1`, the solver would execute the body of the rule associated to the `At` predicate which, in turn, would add the `gt` subgoal. Finally, the new sobgoal would be achieved by executing the code within the rule associated to the `GoingTo` predicate which would produce a new subgoal `at` that, at this stage, could unify with the initial fact `at_0` leading to a solution for the whole problem.

Notice that the sequence of the above steps is not related to the language but to the solver. In particular, choosing _when_ to call the consistency check procedures might affect strongly the overall performance of the resolution process.

### Reusable resources

Reusable resources are another predefined type offered by the solver and build on top of the basic logic core. The semantic of a reusable resource is that concurrent usages of the same resource cannot exceed the capacity of the resource. Since the sole distinctive element among the different reusable resources is the capacity, the reusable resource type is completely defined. Specifically, the reusable resource is defined as a type having a single predefined predicate called `Use` with an `amount` argument representing the amount of resource usage. The `Use` predicate inherits from the `IntervalPredicate` the `start`, `end` and `duration` arguments as well as its temporal constraints. Consequently, facts of type `Use` represent the usage of an amount of a resource in a given temporal interval. In addition, reusable resources have a single field called `capacity` which can be passed to the resource through its constructor. Finally, reusable resources has a single constructor which instantiates the capacity of the resource.

The application programming interface (API) for a reusable resource is the following:

```
class ReusableResource {

  real capacity;

  ReusableResource(real capacity) : capacity(capacity) {
    capacity >= 0;
  }

  predicate Use(real amount) : IntervalPredicate() {
    amount >= 0;
  }
}
```

Notice that the capacity of the resource is constrained to be greater or equal than zero. Similarly, the amount of each resource usage is constrained to be between zero and the resource capacity. Furthermore, as a reinforcement to what has been said till now, it is worth saying that creating such a type would not be enough for defining a reusable resource. This is because, in the above code, there is no trace of the specified algorithm which would avoid the temporal overlapping of too much resource usages. For this reason reusable resources have been implemented in a native language and not just in the domain description language.

The following code shows an example of reusable resources usage.

```
ReusableResource rr = new ReusableResource(5);

fact use = new rr.Use(amount:3, duration:5);
use.start >= 10;
```

### Consumable resources

Consumable resources are another predefined type offered by the solver. The semantic of a consumable resource is that, despite productions and consumptions, its level must be within a max and a min value. Associated to consumable resources, two predefined predicates called `Produce` and `Consume` each one with its `amount` argument are intended for representing resource productions and resource consumptions. Similarly to the previous timelines, both the predicates inherit from the `IntervalPredicate`, therefore there is no need to define `start`, `end` and `duration` arguments nor to introduce temporal consistency constraints. Consumable resources have two fields called `min` and `max`, representing the minimum and maximum availability of the resource. Additionally, consumable resources have two fields called `initial_amount` and `final_amount`, representing the initial and final amount of the resource. Finally, consumable resources have a single constructor which takes four parameters representing the minimum and maximum availability of the resource and the initial and final amount of the resource.

The API for a consumable resource is the following:

```
class ConsumableResource {

  real min;
  real max;
  real initial_amount;
  real final_amount;

  ReusableResource(real min, real max,
                     real initial_amount, 
                     real final_amount) : min(min),
                       max(max),
                       initial_amount(initial_amount),
                       final_amount(final_amount) {
    min <= max;
  }

  predicate Produce(real amount) : IntervalPredicate() {
    amount >= 0;
  }

  predicate Consume(real amount) : IntervalPredicate() {
    amount >= 0;
  }
}
```

Notice that the minimum availability of the resource is constrained to be lower than the maximum availability of the resource.

The following code shows an example of consumable resources usage.

```
ConsumableResource cr = new ConsumableResource(-2, 7, 1, 5);

fact p = new cr.Produce(amount:3, duration:5);
p.start >= 10;
fact c = new cr.Consume(amount:1, duration:5);
c.start >= 10;
```

### Batteries

Batteries are similar to consumable resources having the minimum availability of the resource constrained to be greater or equal than 0. The behavior, however, is slightly different. Specifically, batteries allow overproductions. In other words it is allowed to exceed the upper limit, however, the surplus is lost. In addition, productions are called charges.

The API for a battery is, therefore, is the following:

```
class Battery {

  real min;
  real max;
  real initial_amount;
  real final_amount;

  ReusableResource(real min, real max,
                     real initial_amount,
                     real final_amount)
                     : min(min),
                       max(max),
                       initial_amount(initial_amount),
                       final_amount(final_amount) {
    min >= 0;
    min <= max;
  }

  predicate Charge(real amount) : IntervalPredicate() {
    amount >= 0;
  }

  predicate Consume(real amount) : IntervalPredicate() {
    amount >= 0;
  }
}
```

## From PDDL to timelines

The following timelines have been introduced to simplify the modeling of classical planning problems. Given the different notion of causality, indeed, it turned out to be useful the introduction of new timeline types which help in the resolution modeled problem.

The overall idea is to introduce a new type, called `PropositionalAgent`, to represent classical planning agents able to execute both simple and durative actions. The predicates for these agents resemble the actions of classical agents. For example, a classical action like `pick-up(x - block)` is translated into a predicate `PickUp(Block x)`. The body of the rules will contain a goal for each action precondition as well as a fact for each action effect. It is worth to recall that it is possible to put disjunctions within the body of the rules, hence classical planning disjunctions can be easily modeled. Finally, facts and goals are temporally constrained to atoms representing the action in an intuitive way (i.e. preconditions are before the action which is before the effects and, in case of durative actions, overall conditions are constrained to be during the action).

A second type of timeline, called `PropositionaState`, is used for representing the state. Also in this case the predicate signature (predicate symbol and its arguments) is easily translatable however, since our framework cannot reason on false facts, we will add a `polarity` argument to tackle negative atoms. Unlike classical planning, in which atoms that are not not explicitly said to be true are assumed false, the initial state has to be defined extensively by introducing facts and constraining their `start` argument to be equal to the `origin` variable. Finally, goals of the problems will be added as goals such that their `end` argument is constrained to be equal to the `horizon` variable.

It is worth to notice that constraint among actions and state are not necessarily forced to be as those of classical planning. Specifically, we can easily model situations like states which change some time after an action.

### Propositional agents

As already mentioned, agent timelines have been introduced for representing classical planning agents able to perform (durative) actions. Specifically, predicates associated to such agents are intended to represent the actions of classical planning agents. Atomic formulas associated to agents can overlap in a free way. Further constraints can be added in order to respect a classical planning rule, called _no moving targets_, which prevents two actions to overlap when they simultaneously make use of a value and one of the two is accessing the value to update it. In other words, any action which has a precondition _p_ cannot temporally overlap with an action which has an effect _&not;p_. The idea behind this rule is that any reliance on the values at the points of change is unstable. Despite this rule looks anachronistic in a model that takes into account the time, some benchmark domains exploit it to get a desired behavior. Furthermore, since durative actions are kinda like two classical actions separated by a temporal interval, the no moving targets rule applies both to the start and to the end of the actions. Practically speaking, adding the ordering constraints dictated by the no moving target rule to the start and to the end of the actions, if needed, is the main reason for introducing the `Agent` type.

Similarly to state-variables, in order to define an agent it is sufficient to define a new derived type whose base type is a `PropositionalAgent`. All instances of the derived type will be, consequently, agents and the predicates defined within the new type will be considered as predicates of an agent. This allows the modeler to define agent predicates at domain definition phase. It is user's responsability, however, conversely to the state-variable case, to inherit from the `IntervalPredicate`, in order to represent durative actions, or from the `ImpulsivePredicate`, for representing classical actions.

The following code shows an example of definition of an agent. The content of the rule is omitted for sake of space.

```
class BlocksAgent : PropositionalAgent {

  predicate PickUp(Block x) : ImpulsivePredicate {
    ...
  }

  predicate PutDown(Block x) : ImpulsivePredicate {
    ...
  }

  predicate Stack(Block x, Block y) : ImpulsivePredicate {
    ...
  }

  predicate Unstack(Block x, Block y) : ImpulsivePredicate {
    ...
  }
}
```

### Propositional state

The last timeline which has been introduced for representing for representing classical planning problem is the _propositional state_ timeline. This timeline resembles the state of a classical planning problem.

In order to define a propositional state it is sufficient to define a new derived type whose base type is a `PropositionalState`. All instances of the derived type will be, consequently, propositional states and the predicates defined within the new type will be considered as predicates of an agent. This allows the modeler to define classical planning predicates at domain definition phase. Propositional state predicates implicitly inherit from a new predicate called `PropositionalPredicate` which has a boolean argument called `polarity`. This argument is used for representing the polarity of classical planning predicates. Furthermore, `PropositionalPredicate` implicitly inherit from the `IntervalPredicate`, therefore there is no need to define `start`, `end` and `duration` arguments.

The `PropositionalState` type has been provided for adding implicit constraints consisting in the threats as defined in partial order planning. Specifically, ordering constraints will be added between two atoms if their arguments, except fro the `polarity`, unify and the two atoms overlap in time.

An example of propositional state timeline is given by

```
class BlocksState : PropositionalState {

  predicate HandEmpty() {
    ...
  }

  predicate Clear(Block x) {
    ...
  }

  predicate OnTable(Block x) {
    ...
  }

  predicate On(Block x, Block y) {
    ...
  }
}
```

in which the content of the rules is omitted for sake of space.

### Putting it all together

Now that we have the basic ingredients to define a classic planning problem, we will see how we can combine them. The basic idea is that we need an agent and a state. In case the \texttt{:typing} requirement is present, the first thing to do is to define types. The definition of types is given directly by the classical problem. We just introduce a basic type called Object, representing the topmost element of the type hierarchy, with an integer member called \texttt{id}. Consider, for example, the 4 Op-blocks world domain in which the only type is \texttt{block}, we can define it as

```
class Object {

  int id;

  Object(int id) : id(id) {}
}

class Block : Object {

  Block(int id) : Object(id) {}
}
```

The second step is to define the state. Since we need to assign goals to the agent, the state needs a reference to the agent. We will exploit the forward declaration capabilities and will use the agent reference before defining it. So, farther on with the 4 Op-blocks world domain, we have

```
class BlocksState : PropositionalState {

  BlocksAgent agent;

  BlocksState(BlocksAgent agent) : agent(agent) {}

  .
  .
}
```

Analogously, since the agent needs to assign goals to the state, it needs a reference to the state. So, continuing with our 4 Op-blocks world domain, we have

```
class BlocksAgent : PropositionalAgent {

  BlocksState propositional_state;

  PropositionalAgent() : propositional_state(new BlocksState(this)) {}

  .
  .
}
```

We can now define predicates for our state and for our agent. As already mentioned, the rules for the predicates relative to the state should contain goals on the agent representing the possible actions, properly constrained, for achieving a given goal. On the other hand, the rules for the predicates relative to the agent should contain goals for the preconditions and facts for the effects. We show an example 4 Op-blocks world domain:

```
class BlocksState : PropositionalState {

  BlocksAgent agent;

  BlocksState(BlocksAgent agent) : agent(agent) {}

  predicate Clear(Block x) {
    duration >= 1;
    {
      goal put_down = new agent.Put_down(at:start, x:x);
    } or {
      goal stack = new agent.Stack(at:start, x:x);
    } or {
      goal unstack = new agent.Unstack(at:start, y:x);
    }
  }

  .
  .
}
```

This, on the other hand, is an example, still in the 4 Op-blocks world domain, of a predicate defined for the agent:

```
class BlocksAgent : PropositionalAgent {

  BlocksState propositional_state;

  BlocksAgent() : propositional_state(new BlocksState(this)) {}

  predicate Pick_up(Block x) : ImpulsivePredicate {
    goal clear_x = new propositional_state.Clear(polarity:true, x:x);
    clear_x.start <= at - 1;
    clear_x.end >= at;

    goal ontable_x = new propositional_state.Ontable(polarity:true, x:x);
    ontable_x.start <= at - 1;
    ontable_x.end >= at;

    goal handempty = new propositional_state.Handempty(polarity:true);
    handempty.start <= at - 1;
    handempty.end >= at;

    fact not_ontable_x = new propositional_state.Ontable(polarity:false,
      x:x,
      start:at);
    not_ontable_x.duration >= 1;

    fact not_clear_x = new propositional_state.Clear(polarity:false,
      x:x,
      start:at);
    not_clear_x.duration >= 1;

    fact not_handempty = new propositional_state.Handempty(polarity:false,
      start:at);
    not_handempty.duration >= 1;

    fact holding_x = new propositional_state.Holding(polarity:true,
      x:x,
      start:at);
    holding_x.duration >= 1;
  }

  .
  .
}
```

Now that we have defined all the types, the predicates and rules associated to them, we can define the type instances

```
Block a = new Block(1);
Block b = new Block(2);

BlocksAgent agent = new BlocksAgent();
```

as well as the facts and the goals for our planning problem.

```
fact clear_a = new agent.propositional_state.Clear(polarity:true,
  x:a,
  start:origin);
clear_a.duration >= 1;

fact clear_b = new agent.propositional_state.Clear(polarity:true,
  x:b,
  start:origin);
clear_b.duration >= 1;

fact ontable_a = new agent.propositional_state.Ontable(polarity:true,
  x:a,
  start:origin);
ontable_a.duration >= 1;

fact ontable_b = new agent.propositional_state.Ontable(polarity:true,
  x:b,
  start:origin);
ontable_b.duration >= 1;

fact handempty = new agent.propositional_state.Handempty(polarity:true,
  start:origin);
handempty.duration >= 1;

goal on_b_a = new agent.propositional_state.On(polarity:true,
  x:b,
  y:a,
  end:horizon);
```

Notice that the translation from a classical planning problem to a timeline-based planning problem is pretty straightforward, and, as such, can be easily automated.