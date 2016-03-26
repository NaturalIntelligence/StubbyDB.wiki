Sample Mapping with all options (Not valid)

```yaml
-  request:
	  method: POST
      url: /stubs/(admin|staff|customer|security)/([0-9]+)/2
      post: password=([a-zA-Z0-9]+)
      headers:
      		custom: (\w)
      
   dbset:
      db: <% url.1 %>
      key: <% url.2 %>
      strategy: random
      err:
         file: fault.xml

   response:
   	  status: 500
   	  latency: 3000
   	  #body: single line response
   	  body: >
   	  	multiple line response
   	  	another line
   	  strategy: first-found
      file: authentication.xml
      files: ["authentication.xml", "fault.xml"]
      headers:
      		custom: <% url.2 %>
```