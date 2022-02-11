```

Ideas

Import select statement 
Create JSON from ResultSet 
POST Json to reverse engineering port
Create mapping files from JSON and make search engine and REST end points available. 


End points 


/employee/ 								for CRUD 							JSON (other types too but first JSON)
/employee/search  						for query 							support JSON/TSV/CSV
/employee/search/select  					for query but only accept some fields 	support JSON/TSV/CSV ?select=firstName,lastName

Future 
Long Poll
/employee/search/select/poll/interval/30s		Runs query every 30 seconds and sends results on long poll.   					

Pagination always or only for queries?


/department/id/employee/						for CRUD
/department/id/employee/search				for query


Extra columns _createdAt, _updatedAt, updatedBy (from IAM)
Keep audit log of all actions by user doing them. 
	Audit log available via long poll? Maybe 

Integration points for all ACTIONS. Before and after. 

/model/meta-data 												meta-data end points 	JSON output
/model/meta-data/Employee										meta-data end points 
/model/meta-data/Employee/mixins									meta-data end point for mixins
/model/meta-data/Employee/mixins/rdbms							meta-data end point for mixins
/model/meta-data/Employee/mixins/streams							meta-data end point for mixins
/model/meta-data/Employee/mixins/document-store					meta-data end point for mixins

/model/meta-data/open-api					OpenAPI output 


/admin/health															Health checks 
/admin/monitoring														Monitoring end point 







Inside core
REST
	GET, POST, PUT, UPDATE, PATCH
	QUERY, CREATE, UPDATE/PATCH, READ, DELETE 
RBAC/ACL
DB Mapping 
	Document DB
		MongoDB
		DynamoDB
	RDBMS
		MySQL
		PostGreSQL
CQRS commands 
Meta-data
Integration points 
	HTTP (SSL)	JSON
	TCP/IP (SSL) JSON
	WebSocket (SSL)	JSON
	Stream (request/response) JSON
	Fork Process (pipe) JSON 
	TCP/IP (SSL) Binary
	Stream (request/response) Binary
	Fork Process (pipe) Binary 	

Monitoring 
	health 
	metrics (counts, timing) 

________________________________________

Outside other side of stream 
Large patch 
GraphQL 
Cache Redis

```