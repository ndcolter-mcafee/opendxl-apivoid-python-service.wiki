This sample invokes and displays information about a specific website by invoking the APIVoid API service via DXL.

See [Stats Remained Documentation](Service-Methods#stats-remained) for more details.

The majority of the sample code is shown below:

### Sample Code

```python
# Create the client
with DxlClient(config) as client:

    # Connect to the fabric
    client.connect()

    logger.info("Connected to DXL fabric.")

    # Invoke 'stats remained' method
    request_topic = "/opendxl-apivoid/service/apivoid/iprep/stats"

    req = Request(request_topic)

    res = client.sync_request(req, timeout=60)
    if res.message_type != Message.MESSAGE_TYPE_ERROR:
        res_dict = MessageUtils.json_payload_to_dict(res)
        print(MessageUtils.dict_to_json(res_dict, pretty_print=True))
    else:
        print("Error invoking service with topic '{0}': {1} ({2})".format(
            request_topic, res.error_message, res.error_code))
```

After connecting to the DXL fabric, a _request message_ is created with a topic that targets a "stats remained" method of the APIVoid DXL service.

Note that there is no need to set any payload for the message, as it is empty.

### Output

The output should appear similar to the following:

```json
{
    "credits_expiration": "Sat, 8 Apr 2019 20:51:14 GMT",
    "credits_remained": 24.92,
    "elapsed_time": "0.02",
    "estimated_queries": "311",
    "success": True
}
```

The report associated with the specified host is displayed.
