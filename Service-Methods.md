This page provides details regarding the service methods that are exposed by the APIVoid DXL Python Service. When a `DXL Request` message is received, each of these methods will invoke the corresponding APIVoid Services method and return the result as a `DXL Response` message.

The APIVoid DXL Python Service uses JSON payloads for the `DXL Request` messages. The `DXL Response` message payload is also in JSON format (as it was received from the APIVoid Services).

## IP Reputation

Retrieves and displays the safety reputation of an IP address. 

* **DXL Request Topic**
  * `/opendxl-urlvoid/service/apivoid/iprep
* **Request Fields**  
  * `ip` : IP address to target for the information request.
* **Response**
  * JSON as received from APIVoid Service (see [APIVoid Service documentation](https://app.apivoid.com/dashboard/api/ip-reputation/documentation/))

  
## Domain Reputation

Retrieves and displays the blacklist status of an domain. 

* **DXL Request Topic**
  * `/opendxl-urlvoid/service/apivoid/domainbl
* **Request Fields**  
  * `host` : The host to target for the information request.
* **Response**
  * JSON as received from APIVoid Service (see [APIVoid Service documentation](https://app.apivoid.com/dashboard/api/domain-reputation/documentation/))
  

## DNS Lookup

Retrieves and displays the DNS records of a given type (CNAME, SOA, etc.) for a host. 

* **DXL Request Topic**
  * `/opendxl-urlvoid/service/apivoid/dnslookup
* **Request Fields**  
  * `action` : The type of DNS record to request.
  * `host` : The host to target for the information request.
* **Response**
  * JSON as received from APIVoid Service (see [APIVoid Service documentation](https://app.apivoid.com/dashboard/api/dns-lookup/documentation/))
  

## SSL Info

Retrieves and displays the SSL information for a host. 

* **DXL Request Topic**
  * `/opendxl-urlvoid/service/apivoid/sslinfo
* **Request Fields**  
  * `host` : The host to target for the information request.
* **Response**
  * JSON as received from APIVoid Service (see [APIVoid Service documentation](https://app.apivoid.com/dashboard/api/ssl-info/documentation/))

  
## ThreatLog

Retrieves and displays if a website is present on ThreatLog database. 

* **DXL Request Topic**
  * `/opendxl-urlvoid/service/apivoid/threatlog
* **Request Fields**  
  * `host` : The host to target for the information request.
* **Response**
  * JSON as received from APIVoid Service (see [APIVoid Service documentation](https://app.apivoid.com/dashboard/api/threatlog/documentation/))
  
  
## Email Verify

Retrieves and displays email verification information for a domain. 

* **DXL Request Topic**
  * `/opendxl-urlvoid/service/apivoid/emailverify
* **Request Fields**  
  * `host` : The host to target for the information request.
* **Response**
  * JSON as received from APIVoid Service (see [APIVoid Service documentation](https://app.apivoid.com/dashboard/api/email-verify/documentation/))  


## Domain Age

Retrieves and displays the blacklist status of an domain. 

* **DXL Request Topic**
  * `/opendxl-urlvoid/service/apivoid/domainage
* **Request Fields**  
  * `host` : The host to target for the information request.
* **Response**
  * JSON as received from APIVoid Service (see [APIVoid Service documentation](https://app.apivoid.com/dashboard/api/domain-age/documentation/))  

  
## Parked Domain

Retrieves and displays if a domain (i.e google.com) is actually parked. 

* **DXL Request Topic**
  * `/opendxl-urlvoid/service/apivoid/parkeddomain
* **Request Fields**  
  * `host` : The host to target for the information request.
* **Response**
  * JSON as received from APIVoid Service (see [APIVoid Service documentation](https://app.apivoid.com/dashboard/api/parked-domain/documentation/))

  
## Stats Remained

Retrieves and displays the number of queries that remain for the account associated with the APIVoid API key and the specified API call (IP Reputation, Domain Reputation, etc.).

* **DXL Request Topic**
  * `/opendxl-urlvoid/service/apivoid/<api-call>/stats
  * **Example 1:** `/opendxl-urlvoid/service/apivoid/iprep/stats`
  * **Example 2:** `/opendxl-urlvoid/service/apivoid/dnslookup/stats`
* **Request Fields**  
  * (None)
* **Response**
  * JSON as received from APIVoid Service (see [APIVoid Service documentation](https://app.apivoid.com/dashboard/))

