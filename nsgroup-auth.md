The Name Server Group Auth resource may be used to manage Name Server Groups for authoritative zones.

## Example template

This is an example of one possible configuration. It would be useful when creating a secondary zone. 

```
resource "infoblox_ns_group_auth" “example” {
    name = “example-ns-group”
    comment = “Example Name Server Group“
    grid_default_group = false
    use_external_primary = true
    external_primaries = [
        {
            address = “10.0.0.2”
            name = “ns1.example.com”
            shared_with_ms_parent_delegation = false
            stealth = false
            tsig_key = "dFghJkcXb5tyUio3eWo021=="
            tsig_key_alg = "HMAC-SHA256"
            tsig_key_name = “example-key“
            use_tsig_key_name = true
        },
    ]
    grid_secondaries = [
        {
            gridreplicate = false
            lead = false
            name = “ns2.example.com”
            enablepreferredprimaries = false
            stealth = false
        },
        {
            gridreplicate = false
            lead = false
            name = “ns3.example.com”
            enablepreferredprimaries = false
            stealth = false
        },
    ]
}

```

## Argument Reference

The following arguments are supported:

* `name` - (Required, Default: none) - (String) - The name of the name server group
* `comment` - (Optional, Default: empty) - (String) - Comment field