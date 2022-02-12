To increase flexibility when managing thousands of Resources, Role Grants have
been deprecated in favor of Access Rules, which allow you to grant access based
on Resource Tags and Type. Role Grants will be removed from the Java SDK by March 31, 2022.

The following examples demonstrate the deprecated Role Grants, Dynamic Access
Rules with Tags and Resource Types, and Static Access Rules for backwards
compatibility with Role Grants.

## Important Versioning Caveat
This guide only applies to version 0.9.39 and up of the Java SDK. Prior to
0.9.39, the SDK includes only rudimentary beta support for access rules. Prior
to 0.9.31, it does not support access rules at all. We strongly recommend
upgrading to 0.9.39 when it is available.

## Role Grants (deprecated)

Previously, you would grant a role access to specific resources by ID via role
grants:

```java
Role role = new Role();
role.setName("Engineering");
role = client.roles().create(role).getRole();

Redis resource = new Redis();
resource.setName("Session Cache Server");
resource.setHostname("example.com");
resource.setPort(6379);
resource.setPortOverride(4020);
resource.setTags(java.util.Map.of(
	"env", "staging"
));
resource = (Redis)client.resources().create(resource).getResource();

RoleGrant roleGrant = new RoleGrant();
roleGrant.setRoleId(role.getId());
roleGrant.setResourceId(resource.getId());
roleGrant = client.roleGrants().create(roleGrant).getRoleGrant();
```

## Dynamic Access Rules

When using Access Rules the best practice is to grant Resources access based on
Type and Tags.

```java
// grant access to all dev environment resources in us-west
AccessRule rule1 = new AccessRule();
rule1.setTags(java.util.Map.of(
	"region", "us-west",
	"env", "dev",
));

// grant access to all postgres resources
AccessRule rule2 = new AccessRule();
rule2.setType("postgres");

// grant access to all redis resources in us-east
AccessRule rule3 = new AccessRule();
rule3.setType("redis");
rule3.setTags(java.util.Map.of(
	"region", "us-east",
));

Role role = new Role();
role.setName("Engineering");
role.setAccessRules(java.util.List.of(rule1, rule2, rule3));
role = client.roles().create(role).getRole();
```

## Static Access Rules

If it is _necessary_ to grant access to specific Resources in the same way as
RoleGrants did, you can use Resource IDs directly in Access Rules.

```java
Resource resource = client.resources().get(resourceId).getResource();

Role role = client.roles().get(roleId).getRole();

AccessRule rule = new AccessRule();
rule.setIds(java.util.List.of(resource.getId()));

role.setAccessRules(java.util.List.of(rule));
role = client.roles().update(role).getRole();
```
