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

* `fqdn` - (Required) - (String) - the name of this DNS zone. For a reverse zone, this is in “address/cidr” format. For other zones, this is in FQDN format. This value can be in unicode format. Note that for a reverse zone, the corresponding zoneformat value should be set.

* `view` - (Optional, Default = "default") - (String) - The name of the DNS view in which the zone resides. Example “external”.

* `comment` - (Optional, Default = empty) - (String) - Comment for the zone; maximum 256 characters.

* `zoneformat` - (Optional, Default = "FORWARD") - (String) - Determines the format of this zone. Cannot be updated. Valied values are: FORWARD, IPV4, IPV6

* `restart_if_needed` - (Optional, Default = false) - (Bool) - Restarts the member service. The default value is False. Not readable.

* `prefix` - (Optional, Default = empty) - (String) - The RFC2317 prefix value of this DNS zone. Use this field only when the netmask is greater than 24 bits; that is, for a mask between 25 and 31 bits. Enter a prefix, such as the name of the allocated address block. The prefix can be alphanumeric characters, such as 128/26 , 128-189 , or sub-B.

* `disable` - (Optional, Default = false) - (Bool) - Determines whether a zone is disabled or not. When this is set to False, the zone is enabled.

* `dnsintegrityenable` - (Optional, Default = false) - (Bool) - If this is set to True, DNS integrity check is enabled for this zone.

* `dnsintegritymember` - (Optional, Default = empty) - (String) - The Grid member that performs DNS integrity checks for this zone.

* `externalprimaries` - (Optional, default = empty) - ([]struct)) - The primary preference list with Grid member names and/or External Server structs for this member.

* `externalsecondaries` - (Optional, default = empty) - ([]struct) - The list of external secondary servers.

* `gridprimary` - (Optional, default = empty) - ([]struct) - The grid primary servers for this zone.

* `gridsecondaries` - (Optional, default = empty) - ([]struct) - The list with Grid members that are secondary servers for this zone.

* `locked` - (Optional, Default = false) - (Bool) - If you enable this flag, other administrators cannot make conflicting changes. This is for administration purposes only. The zone will continue to serve DNS data even when it is locked.

* `lockedby` - (Optional, Default = empty) - (string) - The name of a superuser or the administrator who locked this zone (read-only)

* `networkview` - (Computed) - (string) - The name of the network view in which this zone resides (read-only)

* `nsgroup` - (Optional, Computed) - (string) - The name server group that serves DNS for this zone.

* `soaserialnumber` - (Optional, Computed) - (Int) - The SOA serial number to be used in conjunction with set_soa_serial_number (read-only)

* `soattl` - (Optional, Default = empty) - (Int) - The Time to Live (TTL) value of the SOA record of this zone. This value is the number of seconds that data is cached.

* `soanegativettl` - (Optional, Default = empty) - (Int) - The negative Time to Live (TTL) value of the SOA of the zone indicates how long a secondary server can cache data for “Does Not Respond” responses.

* `soarefresh` - (Optional, Default = empty) - (Int) - This indicates the interval at which a secondary server sends a message to the primary server for a zone to check that its data is current, and retrieve fresh data if it is not.

* `soaretry` - (Optional, Default = empty) - (Int) - This indicates how long a secondary server must wait before attempting to recontact the primary server after a connection failure between the two servers occurs.

* `allowupdate` - (Optional, Default = empty) - (Struct) - Determines whether dynamic DNS updates are allowed from a named ACL, or from a list of IPv4/IPv6 addresses, networks, and TSIG keys for the hosts. Either an 'Address ac' struct or a 'TSIG ac' struct array.
    - `addressac`:
        + `address` - (String) - The address this rule applies to or “Any”.
        + `permission` - (String) - The permission to use for this address. Allowed values = ALLOW or DENY
    - `tsigac`:
        + `tsigkey` - (Optional, Default = empty) - (String) - A generated TSIG key. If the external primary server is a NIOS appliance running DNS One 2.x code, this can be set to :2xCOMPAT.
        + `tsigkeyalgorithm` - (Optional, Default = "HMAC-MD5")- (String) - The TSIG key algorithm. Accepted values are: "HMAC-MD5" or "HMAC-SHA256"
        + `tsigkeyname` - (Optional, Default = empty) - (String) - The name of the TSIG key. If 2.x TSIG compatibility is used, this is set to ‘tsig_xfer’ on retrieval, and ignored on insert or update.
        + `usetsigkeyname` - (Optional, Default = false) - (Bool) - Use flag for: "tsigkeyname"
 
