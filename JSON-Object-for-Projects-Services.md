**Projects Service**
```
Index:
{
        private String profileId;
	private String projectTitle;
	private String client;
	private String projectStatus;
	private Integer duration;
	private String projectDetails;
	private Integer projectMembers;
	private String role;
	private String projectLocation;
	private String projectAt;
	private Integer teamSize;
	private String skills;
	private String projectURL;
}


Indexer:
{ 
        private String sourceNodeType;
	private SourceNodeProperty sourceNodeProperty;
	private String targetNodeType;
	private TargetNodeProperty targetNodeProperty;
	private String relationshipName;
	private RelationshipProperty relationshipProperty;
}

RelationshipProperty:
{	
        private String relationshipName;
}


SourceNodeProperty:
{
	private String projectTitle;
} 


public class TargetNodeProperty:
{
	private String profileId;
}
```