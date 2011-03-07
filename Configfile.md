```[
{
    	"data" : "DNS Questions",
	"attr" : { "id" : "DNS", "type" : "folder" },
	"children" : [
	{
		"data" : { "title" : "Top domains"},
		"attr" : { "myid" : "Q1", "myQuestionUrl" : "select count(*) as Count, lower(rsplit(qname,2)||'.'||rsplit(qname,1)) as Domain from dns group by domain order by count desc limit 1000", "type" : "table", "link_Array" : "off,_list_addr" }
	},
```