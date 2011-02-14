This is the official homepage for packetquery, a simple tool to make SQL-queries agains PCAP-files, making packet-analysis and building statistics simple and quick. Packetquery was previously know as DNS2db but was renamed in 2011 when it was rebuilt to handle other protocols than DNS. 

# Basics
```
# psql -s "select count(*) as no_dns from dns" packets.pcap 
[[ "count(1)" ],
[122537]]
# 
```

# Resources
* [Installation](installation) instructions
* [Examples](examples) how to user packetquery
