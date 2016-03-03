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

## Specific transformation rules

## Xpress-Annotations

During the process of transformation the generator creates annotations to mark decisions made by the procedure. Since not all features of EXPRESS can be handled by an OO language like Java, additional information are needed to support the P21 reading and writing process. 

The namespace of *XpressModel*-Annotations is `http://www.bitub.de/express/XpressModel`.

### Properties

Key | Values | Description
----|--------|------------
name | *text* | Name of original entity or type
kind | `{new,generated}`| Kind of M2M specific transformation approach

 
