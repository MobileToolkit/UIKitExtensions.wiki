UIDevice extensions:
----

###UIDevice (ExtendedInfo):

  * Device's exact model identifier, eg. @"i386", @"iPhone2,1", @"iPad3,1", etc.
        
        @property(nonatomic, readonly) NSString * modelIdentifier;

  * Human-readable version of modelIdentifier, eg. @"iOS Simulator", @"iPhone 3GS", @"iPad Air", etc.

        @property(nonatomic, readonly) NSString * modelName;