This is the official homepage for packetquery, a simple tool to make SQL-queries agains PCAP-files, making packet-analysis and building statistics simple and quick. Packetquery was previously know as DNS2db but was renamed in 2011 when it was rebuilt to handle other protocols than DNS. 

# Basics
Look how easy it's to count DNS-packets in a PCAP-file.
```
# psql -s "select count(*) as count_dns from dns" packets.pcap 
[[ "count_dns" ],
[122537]] 
```

See more examples in our [[Examples]](example-page)!

# Resources
* [[Installation]](installation) instructions
* [[Examples]](examples) how to user packetquery
