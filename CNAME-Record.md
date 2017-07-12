The CNAME_Record resource allows for the creation and management of a CNAME_Record on infoblox.
#### Example Usage
```terra
resource "infoblox_cname_record" "cname_record_demo" {
       name = "cdtest.test-ovp.bskyb.com"
       canonical = "test-ovp.bskyb.com"
       comment = "Comment for cname record"
       view = "external"
       ttl = 500
}
```
#### Argument Reference
The following arguments are supported:

* `name` - (Required) - The name for a CNAME record in FQDN format. This value can be in unicode format.

* `canonical` - (Required) - Canonical name in FQDN format. This value can be in unicode format.

* `comment` - (Optional, Default = empty) - Comment for the record; maximum 256 characters.

* `view` - (Optional, Default = "default") - The name of the DNS View in which the record resides. Example: “external”.

* `ttl` - (Optional, Default = empty) - The Time To Live (TTL) value for record. A 32-bit unsigned integer that represents the duration, in seconds, for which the record is valid (cached). Zero indicates that the record should not be cached.