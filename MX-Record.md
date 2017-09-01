**THIS PAGE IS A WORK IN PROGRESS**

This resource allow to deploy MX records using terraform.

Example template 

```
resource "infoblox_mx_record" "examplemx" {
  name = "testzone.example.com"
  comment = "this is a comment"
  disable = false
  mail_exchanger = "mx1.example.com"
  ttl = 3600
  use_ttl = true
  view="default"
}
```

**Argument Reference**

The following arguments are supported: 

* `name` -  Name of the zone you want to create the MX record in
* `comment` - A comment on the record
* `disable` - Is the record disabled
* `ddns_principal` - The GSS-TSIG principal that owns this record
* `ddns_protected` - Determines if the DDNS updates for this record are allowed or not
* `mail_exchanger` - Mail exchanger name in FQDN format. This value can be in unicode format
* `ttl` - The Time To Live (TTL) value for record. A 32-bit unsigned integer that represents the duration, in seconds, for which the record is valid (cached). Zero indicates that the record should not be cached.
* `use_ttl` - Use flag for: ttl
* `view`- The name of the DNS view in which the record resides.