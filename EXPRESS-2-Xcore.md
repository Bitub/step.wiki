# EXPRESS 2 Xcore Model Transformation

 This page holds a documentation concerning the transformation.

- [ ] Principle description
- [ ] Specific rules
- [ ] Annotations

## Why M2M

EXPRESS is a standardized language (ISO 10303-11) which is used to model product data. It has an object flavour rather than a strict OO character. This means, that it supports the meaning of types and inheritance but does not follow strictly the meaning of type safety or a model-driven approach.

Actually, an EXPRESS schema is produced by a mixture of a model-driven process during design phase and an individual reasoning process during life-time. This fact sets up a challenge for any programmer of OO languages.
Up to now, there are different approaches to provide OO APIs.

## Principle transformation 

In principle each ENTITY corresponds to a class definition. Abstract entities are mapped to abstract classes. Sub classes are always disjoint (i.e. ONE OF). 

Each TYPE represents a datatype. The only distinction between TYPE and ENTITY in EXPRESS is based on additional properties and the ability of inheritance. So a TYPE might be an alias for a builtin datatype (i.e. REAL). In principle the M2M method recognizes pure aliases and will replace a TYPE reference by its transitive referenced basic datatype. Special types are SELECT and any type of aggregation (ARRAY, LIST, SET and BAG).

A SELECT is always generated a class by flatting all its transitive referenced concepts. The approach of aggregations depends on whether it is a builtin datatype or a reference datatype. 

## Specific transformation rules

### Nested aggregations

### Inverse delegation rules

## Limitations

Version 0.2

***

- No WHERE rules are embedded
- No Functions are embedded
- Derived attributes are marked as derived but will not be computed (since this feature is based on functions)

## Xpress-Annotations

During the process of transformation the generator creates annotations to mark decisions made by the procedure. Since not all features of EXPRESS can be handled by an OO language like Java, additional information are needed to support the P21 reading and writing process. 

The namespace of *XpressModel*-annotations is `http://www.bitub.de/express/XpressModel`.

### Properties

Key | Values | Context | Description
----|--------|---------|------------
name | *text* | class, method, property | Name of original entity or type
type | {mapped, delegate, nested} | class, method, property | Type of approach


 
