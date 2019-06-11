Welcome to the GO_Shapes wiki!

[[Shex-Resources]]

Shapes are intended to capture the basic schema of the GO-CAM modeling pattern.  Technically, shape-driven code can be used to validate models created in the Noctua UI or models created elsewhere.  Validation should provide intelligible feedback about how the models do or do not align with the GO-CAM schema.  

Here are examples of parts of the schema

 * each instance should generally have a single rdf:type assertion
 * A cell component should have at most one part_of assertion, to a cell (and the cell to zero or one gross anatomical structures; and that to zero or one organisms; and when we extend noctua, to populations...)