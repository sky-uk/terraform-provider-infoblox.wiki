This resource can be used to create and manage users within the infoblox appliance. 

## Example template : 

``` 
resource "infoblox_admin_user" "testadmin" {
        name = "testadminuser"
        comment = "this is a comment"
        email = "exampleuser@domain.internal.com"
        admin_groups = "APP-OVP-INFOBLOX-READONLY"
        password = "c0a6264f0f128d94cd8ef26652e7d9fd"
}

```

## Template usage and fields description 

name - the username we want to create 

comment - A comment on the user account 

email - Email address of the user 

admin_groups - the group the user belongs to 

password - The user's password 
