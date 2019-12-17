This project aims to create a single repository for the multiple TestSuites needing object models and coders of the different objects and interactions described by the GRIM-RPR FOM. The need for this project stems from the fact that multiple TestSuites require models and coders for a variety of Structures that are present in multiple objects and interactions. For example, the EntityTypeStruct is present to describe an Entity in a BaseEntity but also to describe the munitionType in a WeaponFire. TestSuites working on instances of objects or interactions can now rely on this compiled project as a dependency.

# GrimRprFom package
This package contains the java representation of objects described in the GRIM-RPR FOM documents. However, some modifications had to be performed in order to adapt Java's signed integer representations to the unsigned components described through HLA integers. To adequately represent these numbers, the Java objects are typically a size up.

For example, an HLA octet (therefore unsigned) could contain any number between 1 and 256 while a java byte goes between -128 and 127. Adequately representing the number 200 would therefore require a java data type of short rather than a byte. 

# Dis plugin
The package contains the necessary algorithms and methods to switch from java objects to their DIS PDUs and vice-versa. An important part of this is performing the "size up" conversion discussed above for some of the objects.

While some parts of the PDUs described by open-dis-java already understand and implement this feature, it is not performed for every value and therefore needs to be taken care of for some of them. See the IVCT's models-encoders wikis for a more thorough explanation of the ramifications of this discrepancy.

The other task performed by the dis_plugin package is to unpack and pack bytes of entity types through a double structure. The reason for this at first unintuitive task is the dual representation of ParameterValues. A single structure covers two implementations, something simple to represent in java but not in PDUs. ParameterValues therefore need to hold both Double values and EntityTypes. By looking into the DIS descriptions of encoding, the EntityType was encoded into a byte array of equal size to the double and transmitted through this channel. 