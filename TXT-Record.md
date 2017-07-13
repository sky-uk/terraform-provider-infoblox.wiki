The TXT_Record resource allows for the creation and management of a TXT_Record on infoblox.
#### Example Usage
```terra
resource "infoblox_txt_record" "txt_record_demo" {
       name = "testrecord.test-ovp.bskyb.com"
       text = "some text"
       comment = "Comment for txt record"
       view = "external"
       ttl = 500
       use_ttl = true
}
```
#### Argument Reference
The following arguments are supported:

* `name` - (Required) - (String) - The name for a TXT record in FQDN format. This value can be in unicode format.

* `text` - (Required) - (String) - Text associated with the record. It can contain up to 255 bytes per substring, up to a total of 512 bytes. To enter leading, trailing, or embedded spaces in the text, add quotes around the text to preserve the spaces.

* `comment` - (Optional, Default = empty) - (String) - Comment for the record; maximum 256 characters.

* `view` - (Optional, Default = "default") - (String) - The name of the DNS View in which the record resides. Example: “default”.

* `ttl` - (Optional, Default = empty) - (Int) - The Time To Live (TTL) value for record. A 32-bit unsigned integer that represents the duration, in seconds, for which the record is valid (cached). Zero indicates that the record should not be cached. Requires `use_ttl` to be set true in order to be active.

* `use_ttl` - (Optional, Default = false) - (Bool) - Use flag for: ttl