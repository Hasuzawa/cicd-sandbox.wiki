An example of resource architecture diagram
```mermaid
architecture-beta
    group api1(cloud)[VPC]
    group api2(cloud)[subnet] in api1

    junction j1 in api2
    junction j2 in api2
    junction j3 in api2

    service server1(server)[Shop A] in api2
    service server2(server)[Shop B] in api2
    service server3(server)[Shop C] in api2

    server1: R -- L: j1
    server2: R -- L: j2
    server3: R -- L: j3
    j1:B -- T:j2
    j3:T -- B:j2
    j2:R -- L:public

    service public(server)[internet]
```