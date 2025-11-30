### PawScript Language Manual
# Environment

> Each [[PawScript Program]], each [[PawScript Source Library]], and each [[Macro]] in PawScript has its own **Environment**, consisting of a catalog of Local Variables, an Inherited Library (equivalent to the Restricted Library in which it was defined, at the time of definition), a Restricted Library (used as a staging area for preparing Libraries for child environments, but often just a second reference to the Inherited Library), a Command Registry, a Macro Registry, an Object Registry, a catalog of Exports, MetaData regarding Imports, and Debug and Error Logging Configurations.
