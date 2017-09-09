#### Decommission a node before shutdown

```
curl -XPUT localhost:9200/_cluster/settings -d '{
  "transient" :{
      "cluster.routing.allocation.exclude._ip[_name|_id]" : "10.0.0.1"
   }
}';echo
```