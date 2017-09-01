This resource allow to deploy MX records using terraform.

Example template 

```
resource "infoblox_mx_record" "testmx" {
name = "testzone.example.com"
}
```

**Argument Reference**

The following arguments are supported: 

* `name` -  Name of the zone you want to create the MX record in.