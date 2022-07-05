Eclipse Transformer 0.5.0

* New plugin for [Bnd](https://github.com/bndtools/bnd) to perform transformations during a build using Bnd.
* Update Bnd dependency to 6.3.1.
* Using of wildcard at the end of package names was fixed.
* Folder relocation of resources based upon package renaming was fixed to work on all resource types.
* Duplicate entries in an input zip file are ignored with a warning logged. 
* Default Jakarta rule set was significantly improved.
* The maven plugin was redone to add a `jar` and `transform` goals. The old `run` goal is deprecated and will be removed in a future release.
* The selection rule was updated so that the property value is the charset to use for the selected resources. This allows resources to have different charsets than the default UTF-8 charset.
* PropertiesActionImpl was updated to transform the contents of properties resources using a plain text transform.
* XmlActionImpl was updated, and added to the used actions, to transform the contents of xml files using a plain text transform.
* JavaActionImpl was updated to support direct transforms in java files using a plain text transform.