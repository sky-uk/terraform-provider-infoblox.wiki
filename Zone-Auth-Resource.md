The Zone_Auth resource allows for the creation and management of forward and reverse authoritative zones on infoblox.
#### Example Usage
```terra
resource "infoblox_zone_auth" "paas_forward_zone" {
  fqdn = "paas-testing.com"
  comment = "Created a forward zone and updated it again"
  zoneformat = "FORWARD"
  view = "default"
  disable = false
  dnsintegrityenable = true
  dnsintegritymember = "s1ins01.devops.int.ovp.bskyb.com"
  locked = false
  soattl = 1800
  soanegativettl = 1200
  soarefresh = 300
  soaretry = 130
  allowupdate = [
      {
        type = "addressac"
        address = "192.168.234.11"
        permission = "DENY"
      },
      {
        type = "tsigac"
        tsigkey = "0jnu3SdsMvzzlmTDPYTceA=="
        tsigkeyalgorithm = "HMAC-SHA256"
        tsigkeyname = "abc.key"
        usetsigkeyname = true
      },
      {
        type = "addressac"
        address = "192.168.101.11"
        permission = "ALLOW"
      },
      {
        type = "addressac"
        address = "192.168.111.10"
        permission = "ALLOW"
      },
    ]
}

resource "infoblox_zone_auth" "paas_reverse_zone" {
  fqdn = "192.168.234.0/24"
  comment = "Created a reverse zone and updated it."
  zoneformat = "IPV4"
  view = "default"
  prefix = "128/6"
  disable = false
  dnsintegrityenable = true
  dnsintegritymember = "s1ins01.devops.int.ovp.bskyb.com"
  locked = false
  soattl = 7200
  soanegativettl = 1100
  soarefresh = 150
  soaretry = 110
  allowupdate = [
      {
        type = "addressac"
        address = "192.168.102.11"
        permission = "ALLOW"
      },
      {
        type = "tsigac"
        tsigkey = "0jnu3SdsMvzzlmTDPYTceA=="
        tsigkeyalgorithm = "HMAC-SHA256"
        tsigkeyname = "test.key"
        usetsigkeyname = true
      },
      {
        type = "addressac"
        address = "192.168.101.15"
        permission = "ALLOW"
      },
      {
        type = "addressac"
        address = "192.168.111.10"
        permission = "ALLOW"
      },
    ]
}
```
#### Argument Reference
The following arguments are supported:

* `name` - (Required) - Name for A record in FQDN format. This value can be in unicode format.
