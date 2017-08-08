The NS record resource is for creating NS records and their associated A records.

## Example template

```
resource "infoblox_ns_record" "example" {
    zone_name = "example.com"
    name_server = "ns1.example.com"
    view = "default"
    name_server_addresses = [
        {
            ip_address = "10.0.0.2"
            auto_create_PTR_record = true
        },
        {
            ip_address = "10.0.1.2"
            auto_create_PTR_record = true
        },
        {
            ip_address = "10.0.2.2"
            auto_create_PTR_record = true
        },
    ]
}
```

## Argument Reference
The following arguments are supported:

* `zone_name` - (Required, Default: none) - (string) - The name of the zone where the NS records will be created.
* `name_server` - (Required, Default: none) - (string) - The name of the name server.
* `ms_delegation_name` - (Optional, Default: none) - (string) - MS Delegation Name.
* `view` - (Optional, Default: the default DNS view) - (string) - The name of the DNS view in which the record resides.
* `name_server_addresses` - (Required, Default: none) - (list) - A list of name server IP addresses and for the name_server and their associated PTR records. E.g. ns1.example.com may be resolved to multiple IP addresses.
* `ip_address` - (Required, Default: none) - (string) - An IP address to associate with the name_server.
* `auto_create_PTR_record` - (Optional, Default: true) - (boolean) - Whether a PTR record should be created for the ip_address.