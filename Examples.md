

Or to return the full packetdata for the first 3 packets.
```
# psql -s "select count(*) as count_dns from dns" packets.pcap 
[[ "count_dns" ],
[122537]] 
```

Or to check which name is queried the most.
```
# psql -s "select count(*) as count_dns from dns" packets.pcap 
[[ "count_dns" ],
[122537]] 
```

And which server that makes the most queries.
```
# psql -s "select count(*) as count_dns from dns" packets.pcap 
[[ "count_dns" ],
[122537]] 
```

Or a list of the most 
```
# psql -s "select count(*) as count_dns from dns" packets.pcap 
[[ "count_dns" ],
[122537]] 
```
