This project aims to create a single repository for the multiple TestSuites needing object models and coders of the different objects and interactions described by the GRIM-RPR FOM. The need for this project stems from the fact that multiple TestSuites require models and coders for a variety of Structures that are present in multiple objects and interactions. For example, the EntityTypeStruct is present to describe an Entity in a BaseEntity but also to describe the munitionType in a WeaponFire. TestSuites working on instances of objects or interactions can now rely on this compiled project as a dependency.

# GrimRprFom package
This package contains the java representation of objects described in the GRIM-RPR FOM documents. However, some modifications had to be performed in order to adapt Java's signed integer representations to the unsigned components described through HLA integers. To adequately represent these numbers, the Java objects are typically a size up.

For example, an HLA octet (therefore unsigned) could contain any number between 1 and 256 while a java byte goes between -128 and 127. Adequately representing the number 200 would therefore require a java data type of short rather than a byte. 

# Coders
The Coder package contains the necessary algorithms and methods to switch from java objects to their HLA representation and vice-versa. An important part of this is performing the "size up" conversion discussed above.

This work is needed because the IEEE1516e libraries do not take this difference into account and decode HLAoctets in Java bytes. This difference is taken care by this package, among other things. By filling the unsigned binaries of the number 128, for example, into a signed byte in java, the result is -1. The use of the UnsignedDecoder present in the utils folder is therefore necessary to store the "128" number into a java representation big enough to hold it.
The values represented by the objects are therefore taken care of.

The other task performed by the coder package is to unpack the bytes through the structures described in the RPR fom and create these byte structures when requested. These algorithms have been created by checking the structures as listed through the multiple FOM files and their respective data types.