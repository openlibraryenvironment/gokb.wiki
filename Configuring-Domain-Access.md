# Usage of ACL in GOKb

- Controller functions that manipulate globally relevant objects typically require (at least) `WRITE` privileges for the affected domain class.
- Domains with `READ` access will be shown in the *Search* dropdown
- Domains with `CREATE` access will be shown in the *Create* dropdown
- Search results and the display of single resources require `READ` access
- TagLib functions generally check for `WRITE` privileges
- In some places hyperlinks will be displayed differently based on access (i.e. a field on an object with a linked User might be shown as plain text, a link to the User resource (READ on User), or a dropdown (WRITE on object + READ on User))

# Setting up ACL

GOKb uses [Spring Security ACL](http://plugins.grails.org/plugin/grails/spring-security-acl) to secure access on a domain class basis. Access to each domain is bound to a `KBDomainClass` object. These objects will be created on the first start of the application. To use them in the ACL context, first an AclClass `org.gokb.cred.KBDomainClass` has to be created via the [Spring Security UI](http://plugins.grails.org/plugin/grails/spring-security-ui) ( *Admin* --> *User Management Console* or `/aclClass/create`).



# Allocating Permissions to User Roles

The ObjectIdentity for a specific class must already exist for this to work. Therefore, it will have to be created via the Security UI (`/aclObjectIdentity/create`) first.

## Resource Display

By default, any user with the `ROLE_SUPERUSER` (like the default admin account) will be able to see all domain classes with an existing display template in their *Search* dropdown. Selecting *Domains* will give an overview over all `KBDomainClass` objects. The display template shows various general settings like a sort order for the domain, as well as a matrix representing the role permissions for the selected domain class. Here, different permissions can be granted or revoked on a per-role basis. Permissions can also be edited via the Security UI, although this is a lot more inconvenient compared to the previous method. New Permissions can be generated at `/aclEntry/create`.
