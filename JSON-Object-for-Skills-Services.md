**Skills Service**
```
Index:
{
        private String profileId;
	private String iTSkills;
	private String version;
	private String level;
	private String lastUsed;
}


Indexer:
{ 
        private String sourceNodetype;	
        private SourceNodeProperty sourcenodeproperty;
        private String targetNodeType;
        private TargetNodeProperty targetnodeproperty;
        private String relationshipName;
}

RelationshipProperty:
{	
        private String relationshipName;
}


SourceNodeProperty:
{
	private String skills;
	private String levels;
} 


public class TargetNodeProperty:
{
	private String profileId;
}
```