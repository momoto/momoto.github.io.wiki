Application Access

Select the access level requested when an admin authorizes your app. This will determine which users and content your app may access.

Application

Default access. Provides access only to the service account and any app users and content created by your app.

Enterprise
Allows your app to request access to its own service account, app users and content, as well as existing users and content. This is also required for Enterprise scopes below.

curl https://api.box.com/2.0/folders/0 \
-H "Authorization: Bearer *****"

Seijis-MacBook:~ smomot$ curl https://api.box.com/2.0/folders/0 \
> -H "Authorization: Bearer *****"
{"type":"folder","id":"0","sequence_id":null,"etag":null,"name":"All Files","created_at":null,"modified_at":null,"description":"","size":263,"path_collection":{"total_count":0,"entries":[]},"created_by":{"type":"user","id":"","name":"","login":""},"modified_by":{"type":"user","id":"2014942018","name":"Momoto, Seiji","login":"seiji.momoto@gmail.com"},"trashed_at":null,"purged_at":null,"content_created_at":null,"content_modified_at":null,"owned_by":{"type":"user","id":"2014942018","name":"Momoto, Seiji","login":"seiji.momoto@gmail.com"},"shared_link":null,"folder_upload_email":null,"parent":null,"item_status":"active","item_collection":{"total_count":2,"entries":[{"type":"folder","id":"31500720911","sequence_id":"0","etag":"0","name":"My Box Notes"},{"type":"file","id":"194090777642","file_version":{"type":"file_version","id":"205523056938","sha1":"3adda0a5a35d977bfb97018f3a4b4d85309ad336"},"sequence_id":"0","etag":"0","sha1":"3adda0a5a35d977bfb97018f3a4b4d85309ad336","name":"Box Note.boxnote"}],"offset":0,"limit":100,"order":[{"by":"type","direction":"ASC"},{"by":"name","direction":"ASC"}]}}