The Name Server Group for forwarding zones resource may be used to manage Name Server Groups for forwarding zones.

## Example template
 
```
resource "infoblox_ns_group_forward" "example" {
  name = "example-ns-group"
  comment = "An example of a name server group for forwarding zones"
  forwarding_servers = [
    {
      forward_to = [
        {
	  name = "ns1.example.com"
	  address = "192.168.0.2"
        },
        {
	  name = "ns2.example.com"
	  address = "192.168.0.3"
        },
      ],
      forwarders_only = true
      name = "grid-member01.example.com"
      use_override_forwarders = true
    },
  ],
}
```


## Argument Reference

The following arguments are supported:

* `name` - (Required, Default: none) - (String) - The name of the name server group
* `comment` - (Optional, Default: empty) - (String) - Comment field