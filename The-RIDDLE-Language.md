This section describes the RIDDLE (for oRatIo Domain Definition LanguagE) domain description language which is used by oRatio for representing physical domains. Compared to previous versions of the language (e.g. [Cesta and Oddi, 1996a](https://www.researchgate.net/publication/228818262_DDL_1_A_formal_description_of_a_constraint_representation_language_for_physical_domains)), the current proposal introduces a pure object-oriented approach to the definition of timeline-based domains and problem definitions and, therefore, to allow an higher decomposition of the domain model and an increase of modularity with a consequent reduction of the the overall complexity at design phase. Furthermore, thanks to the object-oriented approach, UML modeling features can be naturally exploited to enhance the design phase. In addition, aspects related to first order logic are further made explicit, allowing a uniform representation of planning and scheduling concepts. Finally, although the language is based on a multi-sorted first order logic core, from which the object-oriented approach comes, it has been designed for allowing extensibility and is, hence, agnostic of complex types such as state-variables or resources.

Overall, the language is structured so that input problems can be decomposed in different _compilation units_ (i.e. several files) which can possibly interact each other. Each compilation unit can contain, in general, several declarations of different types and/or several statements. Such units are given to the solver in different sorted _groups_ (i.e. a list of lists of files). Furthermore, these groups can be sent to solver at different times so as to provide plan adaptation features. Although not strictly required, it is common practice to separate the type declarations from the statements in different units (e.g. a first unit for type declarations and a second unit for statements, so as to resemble classical planning problems). Furthermore, type declarations can be spread on different units so as to improve model decomposition. In this regard, we tried to facilitate the definition of the domains by internally implementing forward declaration. Specifically, types, methods and predicates can be used before of being declared, under the obvious assumption that these types (methods and predicates) are defined sooner or later within the same group of units within which the type (method or predicate) is used (or, alternatively, in a group previously send to the solver). On the contrary, both for defining problem instances and for defining rules' body, statements are always executed sequentially. It is, therefore, not allowed, for example, to use a variable which has not been previously declared.

[[/images/compilation_units.png|Compilation Units]]

To sum up, the suggested methodology, as summarized in the above figure, consists in providing to the solver a set of compilation units containing the definition of types, methods and predicates, so as to inform the solver of the domain model within which it will have to reason. At a later time, a new compilation unit is provided to the solver containing the statements relative to the declaration of the instances, the facts and the goals. At this point, if a solution to the proposed problem exists, the solver will be able to find it and will return `true`, if not, it and will return `false`. Finally, if needed, the solution can be adapted, several times, by providing further compilation units.

The basic core of the architecture provides an object-oriented virtual environment for the definition of objects and constraints among them. Every object in the environment is an instance of a specific _type_. There is, as will be further clear soon, an important distinction between [[primitive types|Primitive types]] (i.e. bools, ints, reals, enums and strings) and user defined [[complex types|Complex types]] (e.g. rovers, trucks, locations, etc.). Before going further, however, it is worth to introduce some naming conventions.

## Sections

* [[Identifiers|Identifiers]]

* [[Primitive types|Primitive types]]

* [[Operators|Operators]]

* [[Complex types|Complex types]]

* [[Predicates|Predicates]]

* [[Facts and goals|Facts and goals]]

* [[Disjunctions and preferences|Disjunctions and preferences]]

* [[Representing Timelines|Representing Timelines]]

* [[From PDDL to timelines|From PDDL to timelines]]