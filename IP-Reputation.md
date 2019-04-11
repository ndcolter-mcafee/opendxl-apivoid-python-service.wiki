This sample invokes and displays information about a specific website by invoking the APIVoid API service via DXL.

See [IP Reputation Documentation](Service-Methods#ip-reputation) for more details.

The majority of the sample code is shown below:

### Sample Code

```python
# Create the client
with DxlClient(config) as client:

    # Connect to the fabric
    client.connect()

    logger.info("Connected to DXL fabric.")

    # Invoke 'stats remained' method
    request_topic = "/opendxl-apivoid/service/apivoid/iprep"

    req = Request(request_topic)
    MessageUtils.dict_to_json_payload(req, {"ip": "90.156.201.27"})

    res = client.sync_request(req, timeout=60)
    if res.message_type != Message.MESSAGE_TYPE_ERROR:
        res_dict = MessageUtils.json_payload_to_dict(res)
        print(MessageUtils.dict_to_json(res_dict, pretty_print=True))
    else:
        print("Error invoking service with topic '{0}': {1} ({2})".format(
            request_topic, res.error_message, res.error_code))
```

After connecting to the DXL fabric, a _request message_ is created with a topic that targets the "IP reputation" method of the APIVoid DXL service.

The next step is to set the payload of the request message. The contents of the payload include the _IP_ to report on).

### Output

The output should appear similar to the following:

```json
{
    "credits_expiration": "Sat, 27 Apr 2019 20:51:14 GMT",
    "credits_remained": 24.92,
    "data": {
        "report": {
            "anonymity": {
                "is_hosting": false,
                "is_proxy": false,
                "is_tor": false,
                "is_vpn": false,
                "is_webproxy": false
            },
            "blacklists": {
                "detection_rate": "0%",
                "detections": 0,
                "engines": {
                    "0": {
                        "detected": false,
                        "elapsed": "0.04",
                        "engine": "EFnet_RBL",
                        "reference": "http://rbl.efnetrbl.org/multicheck.php"
                    }
                    .
                    .
                    .
                    "99": {
                        "detected": false,
                        "elapsed": "0.24",
                        "engine": "MegaRBL",
                        "reference": "https://www.megarbl.net/check"
                    }
                },
                "engines_count": 100,
                "scantime": "0.43"
            },
            "information": {
                "city_name": "Moscow",
                "continent_code": "EU",
                "continent_name": "Europe",
                "country_code": "RU",
                "country_name": "Russian Federation",
                "isp": "LLC Masterhost",
                "latitude": 55.752220153808594,
                "longitude": 37.61555862426758,
                "region_name": "Moskva",
                "reverse_dns": "fe.shared.masterhost.ru"
            }
        }
    },
    "elapsed_time": "0.78",
    "estimated_queries": "311",
    "success": true
}
```

The report associated with the specified host is displayed.
