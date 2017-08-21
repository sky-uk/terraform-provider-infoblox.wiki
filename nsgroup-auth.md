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
* `grid_default_group` - (Optional, Default: false) - (Boolean) - Determines whether or not this group is the grid default name server group. When this value is set the existing default group will cease to be the default. When deleting the resource another group must be set to the default prior to deletion. 
* `use_external_primary` - (Optional, Default: false) - (Boolean) - This flag controls whether the group is using an external primary.
* `external_primaries` - (Optional, Default: empty) - (External Server array) - A list of external primary servers. See 'External server array' below for details of values which can be set.
* `external_secondaries` - (Optional, Default: empty) - (External Server array) - A list of external secondary servers. See 'External server array' below for details of values which can be set.
* `grid_primary` - (Optional, Default: empty) - (Grid Member array) - The grid primary servers for this group. See 'Grid Member array' below for details of values which can be set.
* `grid_secondaries` - (Optional, Default: empty) - (Grid Member array) - The list with Grid members that are secondary servers for this group. See 'Grid Member array' below for details of values which can be set.

### External Server Array attributes

* `address` - (Required, Default: none) - (String) - The IP address of the external server.
* `name` - (Required, Default: none) - (String) - A resolvable domain name for the external DNS server.
* `stealth` - (Optional, Default: false) - (Boolean) - Set this flag to hide the NS record for the primary name server from DNS queries.
* `tsig_key` - (Optional, Default: empty) - (String) - A generated TSIG key.
* `tsig_key_alg` - (Optional, Default: none) - (String) - The TSIG key algorithm. Either `HMAC-MD5` or `HMAC-SHA256`.
* `tsig_key_name` - (Optional, Default: empty) - (String) - The name of the TSIG key.
* `use_tsig_key_name` - (Optional, Default: false) - (Boolean) - Use flag for the tsig_key_name.

