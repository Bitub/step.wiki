# About STEP2Model project 

The basic intention of this project is to provides a model driven approach to STEP and EXPRESS.

The STandard for the Exchange of Product model (STEP) data is standardized as [ISO 10303](https://en.wikipedia.org/wiki/ISO_10303). Its application protocols serve as a central description of the data exchange within the processes of product model lifecycle. The basis of STEP is a modeling language called EXPRESS which already has formal grammar (Wirth syntax notation). 

The [Industry Foundation Classes (IFC)](https://en.wikipedia.org/wiki/Industry_Foundation_Classes) are an example of use of EXPRESS. They provide a reference model of a digital building of generic type. Semantics, geometry and structure are separated. Building component types are strong typed as distinguishable entities. The principle aim of this project is to provide a complete embedding of EXPRESS into the model driven platform of the [Eclipse Modeling Framework (EMF)](https://eclipse.org/modeling/emf). In distinction to other projects, we like to deliver a "full" model API, such that a model can be programmatically created and queried in the same way. This includes settable selects and inverse relations. [Xcore](https://wiki.eclipse.org/Xcore) allows us to generate structural and behavioural features. 

## What is the current state? 

- Interested in specialities of STEP? Read [[Summary STEP (ISO 10303-21)|STEP Part 21 (ISO 10303 21)]]
- Interested in how far EXPRESS is integrated?
- Interested in how the project uses [[EXPRESS to generate Xcore|EXPRESS-2-Xcore]]?
- Interested in how the project reads [[P21 files to create model instances|P21FileReader]]?

## What is the future plan?

- Embedding EXPRESS expression language.
- Deriving attributes
- Integration of MVDXML for model checking
- Bridging MVD and OCL

## Snippets how to use the project

- Coming soon ...

## Other similiar projects

 - [JSDAI](http://www.jsdai.net), Java implementation of Standard Data Interface standard [ISO 10303-22](https://en.wikipedia.org/wiki/ISO_10303-22) and Java binding standard (ISO 10303-27). The main difference to BITUB step is, that we separate the API and resource handling. Any resource binding is delegated to the EMF Ecore core.

 - [bimserver.org](bimserver.org), using Antlr to parse EXPRESS. Generates via custom M2M method a dynamic Ecore model.

 - to be continued