**Location Services**
```
Index:
      {
                private String profileId;
		private String city;
		private String state;
		private String country;
}


Indexer:
{ 
        private String sourceNodetype;	
        private SourceNodeProperty sourcenodeproperty;
        private String targetNodeType;
        private TargetNodeProperty targetnodeproperty;
        private String relationshipName;
        private RelationshipProperty relationshipproperty;
}

RelationshipProperty:
{	
        private String relationshipName;
}

SourceNodeProperty:
{
	private String name;
} 


public class TargetNodeProperty:
{
	private String profileId;
}
```