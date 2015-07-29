# Objective
Our goal is to define a versatile Green's function format that is interoperable across different types of codes and research groups. 

# File format
Green's functions are structures are stored in the HDF5 file format. We recommend using [hdf5 version 2](https://www.hdfgroup.org/HDF5/doc/H5.format.html) or later.

# Notation and Naming
HDF5 files are organized into groups and datasets, summarized as objects, which form a tree structure with the datasets as leaves. Attributes can be attached to each object. The H5GF Green's function file format specification adopts this naming and uses the following notation to depict the tree or its subtrees:


`\-- item`
    An object within a group, that is either a dataset or a group. If it is a group itself, the objects within the group are indented by five spaces with respect to the group name.

`+-- attribute`
    An attribute, that relates either to a group or a dataset.

`\-- data: <type>[dim1][dim2]`
    A dataset with array dimensions dim1 by dim2 and of type <type>. The type is taken from Enumeration, Integer, Float or String and follows the HDF5 Datatype classes. If the type is not mandated by H5MD, <type> is indicated. A scalar dataspace is indicated by [].

`(identifier)`
    An optional item.

`<identifier>`
    An optional item with unspecified name. 