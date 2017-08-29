The `infoblox_ns_group_delegation` resource may be used to manage Name Server Groups for delegated zones.

## Example template
 

```
resource "infoblox_ns_group_delegation" "example" {
  name = "example-ns-group-delegation"
  comment = "An example of a Name Server Group to delegate"
  delegate_to = [
    {
      name = "ns1.example.com"
      address = "192.168.0.3"
    },
    {
      name = "ns2.example.com"
      address = "192.168.1.3"
    },
  ]
}

```

## Argument Reference

The following arguments are supported:

* `name` - (Required, Default: none) - (String) - The name of the name server group.
* `comment` - (Optional, Default: empty) - (String) - Comment field.
* `delegate_to` - (Required, Default: none) - (External Server array) - The list of name servers to delegate to. See 'External server array' below for details of attributes which can be set.


### External Server Array attributes

* `address` - (Required, Default: none) - (String) - The IP address of the external server.
* `name` - (Required, Default: none) - (String) - A resolvable domain name for the external DNS server.