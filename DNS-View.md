The DNS View resource may be used to create and manage Infoblox DNS Views. 

## Example Template

```
resource "infoblox_dns_view" "example-view" {
    name = "ViewExample"
    comment = "Infoblox DNS View Example"
}
```

## Argument Reference

The following arguments are supported:

* `name` - (Required) - (String) - The name of the DNS View

* `comment` - (Optional, Default: none) - (String) - The descriptive comment of the DNS View object. Max 64 characters.
