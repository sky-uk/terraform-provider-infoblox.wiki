The `infoblox_ns_group_stub` resource may be used to manage Name Server Groups for stub zones.

## Example template
 
```
resource "infoblox_ns_group_stub" "example" {
  name = "example-ns-group"
  comment = "An example of a name server group for stub zones"
  stub_members = [
    {
      name = "grid-member01.example.com"
    },
    {
      name = "grid-member02.example.com"
    },
    {
      name = "grid-member03.example.com"
    },
    {
      name = "grid-member04.example.com"
    },
  ]
}
```


## Argument Reference

The following arguments are supported:

* `name` - (Required, Default: none) - (String) - The name of the name server group.
* `comment` - (Optional, Default: empty) - (String) - Comment field.
* `stub_members` - (Required, Default: none) - (Array of grid member name) - The grid members of this stub zone. Note: stub_members makes use of a shared object which has other attributes. Setting these attributes will have no affect. They will be ignored.
* `stub_members -> name` - (Required, Default: none) - (String) - The FQDN of an existing grid member.