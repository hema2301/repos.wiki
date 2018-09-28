**Knows Relationship**
```
{
	private String name;
	@StartNode
	UserNode user;
	@EndNode
	SkillNode skill;
}
```
**LivesIn Relationship**
```
{
	private String name;
	@StartNode
	UserNode user;
	@EndNode
	CityNode city;
}
```
**CertifiedIn Relationship**
```
{
	private String name;
	@StartNode
	UserNode user;
	@EndNode
	ProjectNode projectNode;
}
```
**WorkedIn Relationship**
```
{
	private String name;
	@StartNode
	UserNode user;
	@EndNode
	ProjectNode projectNode;
}
```
**Holds Relationship**
```
{
	private String name;
	@StartNode
	UserNode user;
	@EndNode
	AcademicNode academicNode;
}
```