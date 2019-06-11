Welcome to the GO_Shapes wiki!

[[Shex-Resources]]

Shapes are intended to capture the basic schema of the GO-CAM modeling pattern.  Technically, shape-driven code can be used to validate models created in the Noctua UI or models created elsewhere.  Validation should provide intelligible feedback about how the models do or do not align with the GO-CAM schema.  

Some more background: [Slide Intro to GO-CAMs and Shapes](https://docs.google.com/presentation/d/1TBQ1s8Z3Vnmb97zOyvZmy51xFuvBwsXX0OvcrhYf3F4/edit#slide=id.g5b249b70f6_0_0)

Here are examples of parts of the schema

 * each instance should generally have a single rdf:type assertion
 * A cell component should have at most one part_of assertion, to a cell (and the cell to zero or one gross anatomical structures; and that to zero or one organisms; and when we extend noctua, to populations...)

Examples of Shex in related projects
 * [Shex in Biolink](https://github.com/biolink/biolink-model/blob/master/biolink-model.shex) 

