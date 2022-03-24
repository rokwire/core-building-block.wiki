The Core Building Block includes an auth sub-service that provides the mechanisms used to authenticate and authorize users throughout the Rokwire ecosystem.

## Authentication

## Authorization

### Admin
Admin authorization is managed through the `permission`, `group`, and `role` concepts. Admin accounts may be assigned any combination of these elements to allow for flexible and easy management of privileges across the system. 

#### Permissions
The base unit of admin authorization in the Rokwire ecosystem is the `permission`. Permissions are defined and used by Rokwire services to authorize administrative actions. 

Permissions **must** be:
* **Unique** - Permissions should be globally unique throughout the system. Each permission must be associated with a single implementing service. Two services cannot define a permission with the same name.
* **Static** - The meaning of a permission should remain unchanged once it is defined. Removing access to resources or operations from a permission is likely to break existing workflows. Adding new resources or operations to a permission can result in users gaining more access than originally intended.
* **Global** - Permissions exist outside of the multi-tenancy model and are globally defined across all organizations and applications. This is because permissions are defined by the services and must be consistent throughout the system.
* **Grantable** - Each permission contains a list of approved `assigners`. Only admins with one of these `assigner` permissions will be allowed to grant the permission. 

Aside from the requirements listed above, the exact definition of a `permission` is up to the implementing service, however the following guidelines are recommended:

Permissions **should** be:
* **Specific** - Since permissions are the fundamental authorization unit, they should be defined for a very specific purpose. It is easy to manage multiple permissions once they are defined using `roles` and `groups`, but it will require code changes to split up a permission that was defined too broadly. Usually this will mean that each permission should be associated with a particular:
  * **Resource** -  Permissions should not be shared between endpoints that handle different components of the system. For example, the `/admin/roles` endpoint should have a separate permission from  the `/admin/groups` endpoint.
  * **Operation** - Separate permissions should be defined for read, write, and delete operations. For example, the `PUT` and `POST` operations for each endpoint should have a separate permission from the `GET` operation and the `DELETE` operation. A separate `all_` permission can be created to allow all operations to be performed (in addition to the separate `get_`, `update_`, `delete_` permissions) if all of the operations are commonly assigned together.
* **Descriptive** - Permission names should clearly and concisely describe the actions that they allow the user to take. For example, the permission to grant read access to the "roles" resource should be named `get_roles`.

Using the guidelines described above, the following permissions should be defined for the `/admin/roles` and `/admin/groups` endpoints should use the following permissions:
* `get_roles` - GET /admin/roles
* `update_roles` - PUT, POST /admin/roles
* `delete_roles`- DELETE /admin/roles
* `all_roles`- GET, PUT, POST, DELETE /admin/roles

* `get_groups` - GET /admin/groups
* `update_groups` - PUT, POST /admin/groups
* `delete_groups` - DELETE /admin/groups
* `all_groups`- GET, PUT, POST, DELETE /admin/groups

#### Roles
A `role` is a collection of permissions that can be created to easily assign and manage user access. It can be defined and managed per application, organization pair to enable certain users to perform a specific administrative job within that App/Org. Each role must be given a name and description that clearly conveys its intended purpose and use. Roles may be managed at the system level to prevent organization admins from modifying them.

#### Groups
A `group` is a collection of users that share the same roles and permissions. It can be defined and managed per application, organization pair to allow admins to easily view and manage users with similar responsibilities and privileges. Each group must be given a name that clearly conveys its intended purpose and use. Groups may be managed at the system level to prevent organization admins from modifying them.