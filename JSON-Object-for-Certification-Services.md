**Certification Services**
```
Index:
      {
        private String profileId;
	private String certificationName;
	private String certificationAuthority;
	private String licenseNumber;
	private Integer durationFrom;
	private Integer durationTo;
	private String certificationURL;
}


Indexer:
{ 
        private String sourceNodeType;
	private SourceNodeProperty sourceNodeProperty;
	private String targetNodeType;
	private TargetNodeProperty targetNodeProperty;
	private RelationshipProperty relationshipProperty;
	private String relationshipName;
}

RelationshipProperty:
{	
        private String relationshipName;
}

SourceNodeProperty:
{
	private String certificateName;
        private String certificateLicenseNumber;

} 


public class TargetNodeProperty:
{
	private String profileId;
}
```