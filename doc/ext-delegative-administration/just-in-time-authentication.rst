.. SPDX-FileCopyrightText: 2025-2026 Univention GmbH
.. SPDX-License-Identifier: AGPL-3.0-only

.. _jit-auth:

***************************
Just-in-Time authentication
***************************

Just-in-Time (JIT) authentication extends the delegative administration
feature. Its benefits are realized when used together with the roles defined
for delegative administration.

The goal of JIT authentication is to operate administrative accounts and
managed accounts (user accounts) in separate directory services. This
creates a clear separation of responsibilities:

* Managed user accounts reside in one directory service (Nubus).
* Administrative accounts reside in a separate directory service
  (for example Nubus or Active Directory), referred to as the *upstream IAM*.

Administrative accounts from the upstream IAM are granted administrative
access to Nubus. This approach follows security best practices and complies
with the recommendations of the BSI IT-Grundschutz (IT Baseline Protection),
which recommends managing administrative identities separately and protecting
them with enhanced security controls.

JIT authentication provides:

* Authentication via upstream IAM
* Authorization via guardian roles
* No local administrative accounts
* Minimal stored identity data for the administrative accounts in Nubus

.. _jit-auth-basic-idea:

Basic idea
==========

The technical foundation of Just-in-Time authentication is a trust
relationship between the Identity Provider (IDP) of Nubus and the IDP of the
upstream IAM.

This trust relationship allows users from the upstream IAM to authenticate to
Nubus without having a local user account.

For authorization, Nubus requires information about the roles assigned to the
user. The upstream IAM must provide this information as guardian role strings
used by delegative administration. Nubus evaluates these roles during the UDM
authorization process for the current session.

From a technical perspective the authentication flow is as follows:

* The user starts a UMC login using OpenID Connect (OIDC).
* The request is redirected to the Nubus Keycloak identity provider.
* The user selects the upstream IDP.
* Authentication happens on the upstream IDP.
* The upstream IDP returns an access token containing role information.
* The browser is redirected back to the UMC service.
* UMC reads the roles from the access token and assigns them to the session.
* The user is logged into UMC with permissions derived from these roles.

In this scenario **no user account is created in Nubus**. Nubus trusts the
authorization information provided by the upstream IDP and uses it only for
the current session.

To ensure traceability of administrative actions, Nubus creates a technical
object during the first login. More details are provided in
:ref:`jit-auth-data-protection`.

.. _jit-auth-technial-prerequisites:

Technical prerequisites
=======================

The following components are required for Just-in-Time authentication:

* UCS with the Keycloak App installed
* UMC single sign-on configured using OIDC
* Delegative administration enabled for UMC
* A globally unique identifier (UUID) for user objects in the upstream IAM
* Guardian role information provided by the upstream IAM
* An upstream IDP that supports OpenID Connect
* Just-in-Time authentication is supported only on UCS system roles
  |UCSPRIMARYDN| and |UCSBACKUPDN|

The guardian roles can be provided either directly as an attribute in the
upstream IAM or derived from other data, such as group membership.

.. _jit-auth-data-protection:

Information regarding data protection
=====================================

A key characteristic of Just-in-Time authentication is that administrative
accounts do not have a full representation in Nubus.

Authentication without the upstream IDP is therefore not possible.

Nubus permanently stores **only minimal information** about federated
administrative identities.

To ensure traceability of changes, Nubus stores the identifier provided by the
upstream IAM in a UDM object of type ``users/federated_account``.

This object is **not a real user account**:

* It has no password.
* It has no usable username.
* It cannot be used to authenticate.

Its primary purpose is to ensure the uniqueness of the identifier within Nubus
and to prevent reuse of that identifier.

Additionally, the Nubus Keycloak IDP stores a temporary user object for the
federated identity. These objects also have no password and may be deleted at
any time. They are recreated automatically when the user authenticates again
through the upstream IDP.

The following information is transferred from the upstream IAM to Nubus during
authentication:

* A unique identifier (ID) for the user
  This value is stored permanently in Nubus.
* Role information used for authorization
  This information is used only for the session and is not stored.
* Optionally, a username used as the display name in the UMC session
  This value is not stored.

.. _jit-setup-nubus:

Setup in Nubus (UCS)
====================

This section describes the configuration steps required in Nubus to allow
federated administrative accounts from an upstream identity provider to access
UMC using Just-in-Time authentication.

Since federated users do not exist as normal user objects in Nubus, some
additional configuration is required to ensure that these accounts can access
UMC and that the corresponding federated account objects can be stored in
LDAP.

UMC permissions for federated accounts
--------------------------------------

As described in :ref:`da-limits`, the UMC frontend does not yet support
delegative administration directly. Therefore, federated accounts must be
granted the required UMC permissions via a policy.

To achieve this, all federated account objects are stored in a dedicated LDAP
container and a UMC policy is applied to this container.

1. Create a container object of type ``container/cn`` with the name
   ``federated_accounts`` at the position ``cn=univention,{ldap_base}``

2. Create a ``policies/umc`` policy that allows access to all UDM modules.

3. Configure the policy to allow the UMC operation set ``udm-all``.

4. Link the policy to the ``federated_accounts`` container.

This container serves two purposes:

* It provides a dedicated location for federated account objects.
* It grants UMC frontend permissions through the linked UMC policy.

Enable federated account support in LDAP
----------------------------------------

To allow Nubus to authenticate federated accounts, support for federated
authorization identities must be enabled in the LDAP server configuration.

Run the following command on all LDAP servers in your UCS environment:

.. code-block:: console
   :caption: Enable federated account authentication
   :name: jit-setup-ldap-server

   $ ucr set ldap/authz-regexp/federated-accounts=yes
   $ systemctl restart slapd

This configuration activates the authorization mapping that allows federated
accounts authenticated through the identity provider to be accepted by the
LDAP server.

Keycloak and UMC Single Sign-On
-------------------------------

Just-in-Time authentication relies on OpenID Connect authentication through
Keycloak. Therefore the following components must be installed and configured:

* The **Keycloak App** must be installed in UCS.
* **UMC Single Sign-On using OIDC** must be enabled.

For detailed instructions see:
:external+uv-manual:ref:`central-management-umc-login-single-sign-on-oidc`.

After completing these steps, Nubus is ready to accept federated identities
from the upstream identity provider.

.. _jit-setup-trust:

Setup trust between Nubus IDP and upstream IDP
==============================================

The next step is to establish a trust relationship between the Nubus identity
provider (Keycloak) and the upstream identity provider.

The exact configuration depends on the upstream IAM and identity provider in
use. This section provides a generic overview using a concrete example where
both identity providers are **Keycloak** instances and the trust is implemented
using **OpenID Connect (OIDC)**.

For detailed information about identity brokering in Keycloak see
:cite:t:`keycloak-identity-broker`.

All configuration steps in this section refer to the **Keycloak Admin Console**.

Upstream IDP configuration
--------------------------

First, create a new **OIDC client** in the upstream identity provider that will
be used by Nubus Keycloak for authentication.

This client must provide a stable identifier for each user. The identifier is
mapped to the claim ``nubus_id``.

Suitable identifiers include for example:

* ``guid`` in Active Directory
* ``univentionObjectIdentifier`` in Nubus
* another globally unique user identifier

Configure a **User Attribute mapper** for the client:

``User Attribute`` mapper
   * **User Attribute:** attribute containing the unique user identifier
   * **Token Claim Name:** ``nubus_id``
   * **Claim JSON Type:** ``String``

This mapper ensures that the upstream IDP includes the ``nubus_id`` claim in
the issued OIDC token.

Nubus Keycloak identity provider configuration
-----------------------------------------------

In the Nubus Keycloak realm ``ucs`` create a new **OpenID Connect Identity
Provider** pointing to the upstream IDP.

In addition to the standard OIDC settings, several mappers must be configured
to correctly handle federated users.

``Hardcoded Attribute`` mapper
   * **User Attribute:** ``nubus_federated_account``
   * **Attribute Value:** ``true``

This attribute marks the user as a federated account so that UMC can apply the
appropriate handling.

``Attribute Importer`` mapper
   * **Claim:** ``nubus_id``
   * **User Attribute:** ``nubus_id``
   * **Sync mode:** ``force``

This mapper imports the unique identifier from the upstream IDP into the local
Keycloak user object.

``Username Template Importer`` mapper
   * **Template:** ``${ALIAS}.${CLAIM.nubus_id}``
   * **Target:** ``local``

With this configuration the generated username consists of the identity
provider alias followed by the upstream user identifier, for example:

.. code-block:: console

   myUpstreamIDP.4f0fdab5-2979-4b25-87b7-5ecdf623547e

Keycloak requires several user attributes such as ``email``,
``firstName`` and ``lastName``. Since Just-in-Time authentication aims to
minimize the amount of user data transferred from the upstream IAM, these
attributes are populated with the value of ``nubus_id``.

Create the following ``Attribute Importer`` mappers:

``Attribute Importer`` mapper
   * **Name:** ``override_email``
   * **Claim:** ``nubus_id``
   * **User Attribute:** ``email``
   * **Sync mode:** ``force``

``Attribute Importer`` mapper
   * **Name:** ``override_lastname``
   * **Claim:** ``nubus_id``
   * **User Attribute:** ``lastName``
   * **Sync mode:** ``force``

``Attribute Importer`` mapper
   * **Name:** ``override_firstname``
   * **Claim:** ``nubus_id``
   * **User Attribute:** ``firstName``
   * **Sync mode:** ``force``

Because the ``email`` attribute is populated with a UUID instead of a valid
email address, the default Keycloak email validation must be relaxed.

To adjust the validation:

1. Open **Realm settings** in the ``ucs`` realm.
2. Navigate to **User profile**.
3. Edit the ``email`` attribute.
4. Remove the ``email`` validation rule.

This allows UUID values to be stored in the ``email`` attribute.

.. _jit-setup-umc-client:

Configure UMC OIDC client
=========================

When OIDC single sign-on for UMC is enabled, Nubus automatically creates one or
more OIDC clients in the Keycloak realm ``ucs``. These clients are used by the
UMC servers to authenticate users.

For Just-in-Time authentication additional claims must be included in the OIDC
token issued to UMC. These claims allow UMC to:

* identify federated users
* associate the session with the upstream identity
* apply delegative administration roles

To provide this information, additional client mappers must be configured on
**all UMC OIDC clients** in the ``ucs`` realm.

``User Attribute`` mapper
   * **User Attribute:** ``nubus_id``
   * **Token Claim Name:** ``nubus_id``
   * **Claim JSON Type:** ``String``

A User Attribute mapper that exposes the upstream user identifier to UMC.

``User Attribute`` mapper
   * **User Attribute:** ``nubus_federated_account``
   * **Token Claim Name:** ``nubus_federated_account``
   * **Claim JSON Type:** ``boolean``

A User Attribute mapper that indicates whether the authenticated user is a federated account.

``User Attribute`` mapper
   * **User Attribute:** ``nubus_id``
   * **Token Claim Name:** ``uid``
   * **Claim JSON Type:** ``String``

A User Attribute mapper that maps the upstream identifier to the uid claim used by UMC.

.. note::

   UMC internally expects the ``uid`` claim to identify the user session.
   For federated users this value is derived from ``nubus_id``.

.. _jit-setup-assign-roles:

Assign roles in upstream IDP
============================

We have managed to setup the trust between the Nubus IDP and the upstream IDP
and with the help of various mappers UMC already gets some basic information
about the federated user.

But we also need authorization information in form of guardian roles, be provided by the upstream IAM.

This can be achieved in various ways. We will discuss the following approaches here:

* roles stored directly in a user attribute
* roles derived from group memberships

.. _jit-setup-assign-roles-direct:

Roles attribute in the upstream IDP
-----------------------------------

In some environments the upstream IAM already provides the guardian roles
required by Nubus as a user attribute. In this case the roles can be transferred
directly during authentication without using group-based role mapping.

This approach requires that the upstream IAM exposes a multi-value attribute
containing the guardian roles for the user. In the following examples this
attribute is named ``nubus_roles``.

The authentication process then transfers the roles directly from the upstream
IAM to UMC.

Configuration steps
^^^^^^^^^^^^^^^^^^^

To enable this behavior the ``nubus_roles`` attribute must be forwarded through
the entire authentication chain.

Upstream IDP
~~~~~~~~~~~~

The upstream identity provider must include the ``nubus_roles`` attribute in
the OpenID Connect token.

Create an additional mapper for the OIDC client used for the trust
relationship with Nubus:

``User Attribute`` mapper
   * **User Attribute:** ``nubus_roles``
   * **Token Claim Name:** ``nubus_roles``
   * **Claim JSON Type:** ``String``
   * **Multivalued:** ``true``

This mapper ensures that the upstream IDP includes the ``nubus_roles`` claim
in the token returned after authentication.

Nubus IDP
~~~~~~~~~

Nubus Keycloak must import the claim provided by the upstream IDP.

Create an ``Attribute Importer`` mapper in the OIDC identity provider
configuration:

``Attribute Importer`` mapper
   * **Claim:** ``nubus_roles``
   * **User Attribute:** ``nubus_roles``
   * **Sync mode:** ``force``

This mapper stores the received role information as a user attribute in the
Nubus Keycloak user object.

UMC OIDC clients
~~~~~~~~~~~~~~~~

Finally, the roles must be forwarded to UMC.

For each UMC OIDC client create a ``User Attribute`` mapper:

``User Attribute`` mapper
   * **User Attribute:** ``nubus_roles``
   * **Token Claim Name:** ``nubus_roles``
   * **Claim JSON Type:** ``String``
   * **Multivalued:** ``true``

Authentication flow
^^^^^^^^^^^^^^^^^^^

With this configuration the role information flows through the system as
follows:

* The user authenticates at the upstream IDP.
* The upstream IDP reads the ``nubus_roles`` attribute from the upstream IAM.
* The roles are included in the OIDC token as the claim ``nubus_roles``.
* Nubus Keycloak imports this claim into the local user attribute ``nubus_roles``.
* The UMC OIDC client mapper includes this attribute in the token issued to UMC.
* UMC reads the ``nubus_roles`` claim and uses the corresponding guardian roles for the session.

Advantages
^^^^^^^^^^

This configuration is simple and requires minimal mapping logic because the
roles are already provided by the upstream IAM.

However, it requires that the upstream IAM supports a suitable attribute for
storing the Nubus guardian roles.

.. _jit-setup-assign-roles-groups:

Roles mapped from group membership in the upstream IDP
------------------------------------------------------

In many environments the upstream IAM cannot easily be extended with custom
attributes such as ``nubus_roles``. A more common approach is to derive Nubus
guardian roles from group membership in the upstream IAM.

In this model:

* Users in the upstream IAM are members of groups.
* Each group represents a specific Nubus guardian role.
* The upstream IDP sends the user’s group memberships during authentication.
* Nubus Keycloak maps these groups to corresponding groups in the Nubus IDP.
* These Nubus groups contain the guardian role definitions.

This approach avoids schema extensions in the upstream IAM and allows role
management to remain fully controlled by group membership.

Example structure
^^^^^^^^^^^^^^^^^

The following example illustrates the mapping between upstream groups and
Nubus guardian roles.

.. code-block:: console
   :caption: Example group mapping
   :name: jit-group-structure

   Upstream IDP:
     User: manager-ou1
     Group membership: nubus_manager_ou1
     Path: /nubus_manager_ou1

   Nubus IDP:
     Group: upstream_nubus_manager_ou1
     Attribute: nubus_roles
     Value: udm:default-roles:organizational-unit-admin&udm:contexts:position=ou=ou1,dc=ucs,dc=test

During authentication, membership in ``/nubus_manager_ou1`` in the upstream IDP
results in membership in the group ``upstream_nubus_manager_ou1`` in Nubus
Keycloak. This group provides the guardian role used by UMC.

Configuration steps
^^^^^^^^^^^^^^^^^^^

The configuration requires changes in both the upstream IDP and the Nubus IDP.

Upstream IDP configuration
~~~~~~~~~~~~~~~~~~~~~~~~~~

The upstream IDP must include group membership information in the issued
OpenID Connect tokens.

1. Create a new client scope named ``groups``.
2. Add a mapper of type ``Group Membership`` that maps the user’s groups
   to the token claim ``groups``.
3. Add the ``groups`` scope as a **default client scope** for the OIDC client
   used for the trust relationship with Nubus.

After this configuration the upstream IDP will include a claim similar to:

.. code-block:: json

   {
     "groups": [
       "/nubus_manager_ou1"
     ]
   }

Nubus IDP configuration
~~~~~~~~~~~~~~~~~~~~~~~

In Nubus Keycloak the upstream group memberships must be mapped to local
groups.

1. Create a new client scope named ``groups``.

2. Add the scope ``groups`` to the list of requested scopes in the OIDC identity provider configuration.

3. For each upstream group that represents a Nubus role, create a local group with the ``nubus_roles`` attribute

``Groups``
   * **Name:** ``upstream_nubus_manager_ou1``
   * **Attribute**: ``nubus_roles``
   * **Value**: ``udm:default-roles:organizational-unit-admin&udm:contexts:position=ou=ou1,dc=ucs,dc=test``

4. For each upstream group that represents a Nubus role, create a mapper of type ``Advanced Claim to Group``.

``Advanced Claim to Group`` mapper
   * **Name:** ``group_/nubus_manager_ou1``
   * **Sync mode override:** ``Force``
   * **Claims key:** ``groups``
   * **Claims value:** ``/nubus_manager_ou1``
   * **Group:** ``upstream_nubus_manager_ou1``

These mappers ensure that users authenticated through the upstream IDP become
members of the corresponding group in Nubus Keycloak.

Providing guardian roles to UMC
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The mappers in the previous step sync group membership of users in the upstream IAM
to local groups with role information to the Nubus IDP.
These roles must be included in the tokens issued to UMC.

For each UMC OIDC client, create a client mapper that aggregates the
``nubus_roles`` attributes from all groups of the user.

``User Attribute`` mapper:
   * **Name:** ``nubus_roles_from_groups``
   * **User Attribute:** ``nubus_roles``
   * **Token Claim Name:** ``nubus_roles``
   * **Claim JSON Type:** ``String``
   * **Multivalued:** ``true``
   * **Aggregate attribute values:** ``true``

Authentication flow
^^^^^^^^^^^^^^^^^^^

With this configuration the authentication process works as follows:

* The user logs in to UMC.
* Nubus Keycloak redirects the user to the upstream IDP.
* The upstream IDP authenticates the user and returns the ``groups`` claim.
* Nubus Keycloak maps the upstream groups to local groups.
* The local groups provide the ``nubus_roles`` attribute.
* The UMC client mapper aggregates these roles.
* The resulting ``nubus_roles`` claim is sent to UMC.
* UMC applies the roles for delegative administration in the session.

Automating the configuration
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

In environments with many roles, manually creating the group mappings and
mappers becomes difficult to maintain.

A common approach is to define a configuration that describes the mapping
between upstream groups and Nubus roles and generate the required objects
automatically.

Example configuration:

.. code-block:: console
   :caption: Example mapping configuration
   :name: jit-roles-from-group-example-config

   [
     {
       "upstream-group-name": "/nubus_manager_ou1",
       "group-name": "upstream_nubus_manager_ou1",
       "nubus-roles": "udm:default-roles:organizational-unit-admin&udm:contexts:position=ou=ou1,dc=ucs,dc=test"
     },
     {
       "upstream-group-name": "/nubus_manager_ou2",
       "group-name": "upstream_nubus_manager_ou2",
       "nubus-roles": "udm:default-roles:organizational-unit-admin&udm:contexts:position=ou=ou2,dc=ucs,dc=test"
     }
   ]

A script can use such a configuration to automatically create:

* the corresponding groups in Nubus Keycloak
* the ``nubus_roles`` attributes on the group
* the required ``Advanced Claim to Group`` mappers

.. _jit-test:

Test configuration and troubleshooting
======================================

After completing the configuration you can verify the Just-in-Time
authentication setup by logging in to UMC with an account from the upstream
IAM.

Test login
----------

1. Open the UMC login page.

2. Select **Single Sign-On (OIDC)**.

3. Instead of logging in directly, choose **Or sign in with** and select the
   upstream identity provider.

4. Authenticate with a user account from the upstream IAM.

5. After successful authentication UMC should open and the available UDM
   modules should be visible.

Depending on the assigned guardian roles, you should be able to search,
create, or modify UDM objects.

Logging
-------

Every successful login of a federated user is logged by the UMC server.

You can inspect the log file:

.. code-block:: console

   /var/log/univention/management-console-server.log

Example log entry:

.. code-block:: console
   :caption: Example UMC log message for federated login
   :name: jit-log-message

   2026-03-07T07:58:57.007719+00:00 PROCESS \
     OIDC login federated user '4f0fdab5-2979-4b25-87b7-5ecdf623547e' with \
     roles ['udm:default-roles:organizational-unit-admin&udm:contexts:position=ou=ou1,dc=ucs,dc=test'] \
     pid=348275 logname=MAIN func=oidc.handle_federated_account:191 umcmodule=server requester_ip=10.205.2.83

This message confirms that:

* the user authenticated successfully
* the identifier provided by the upstream IAM was recognized
* the guardian roles were applied to the session

.. _jit-test-faq:

Troubleshooting
---------------

Authentication fails
^^^^^^^^^^^^^^^^^^^^

Authentication is performed by the upstream IDP. If the login process fails
before the browser is redirected back to Nubus, check the logs of the upstream
IAM or identity provider.

After a successful authentication Nubus creates a
``users/federated_account`` object.

You can verify this with:

.. code-block:: console

   $ udm users/federated_account list

Example output:

.. code-block:: console

   DN: univentionObjectIdentifier=4f0fdab5-2979-4b25-87b7-5ecdf623547e,cn=federated_accounts,cn=univention,{ldap_base}
   description: None
   preferred_username: None
   univentionObjectIdentifier: 4f0fdab5-2979-4b25-87b7-5ecdf623547e

If no object is created, check the attribute mapping for ``nubus_id``.

No UMC modules are visible after login
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

If the login succeeds but no UMC modules are visible, the federated account
likely has no UMC permissions.

Verify that a UMC policy is attached to the ``federated_accounts`` container
and that it allows access to the required modules.

Example configuration:

.. code-block:: console

   DN: cn=federated_accounts,cn=univention,{ldap_base}
   type: container/cn
   univentionPolicyReference: cn=organizational-unit-admins,cn=UMC,cn=policies,{ldap_base}

   DN: cn=organizational-unit-admins,cn=UMC,cn=policies,{ldap_base}
   type: policies/umc
   allow: cn=udm-all,cn=operations,cn=UMC,cn=univention,{ldap_base}

Authorization does not work
^^^^^^^^^^^^^^^^^^^^^^^^^^^

If the user can log in but cannot create, modify or search UDM objects,
the ``nubus_roles`` claim is likely missing or incorrect.

To verify the token content:

1. Open the **Keycloak Admin Console**.
2. Navigate to the UMC client in the ``ucs`` realm.
3. Open **Client scopes → Evaluate**.
4. Enter the username and generate the token preview.

The generated user info must contain the following claims:

* ``nubus_id``
* ``nubus_federated_account``
* ``nubus_roles``

Example token content:

.. code-block:: json

   {
     "uid": "4f0fdab5-2979-4b25-87b7-5ecdf623547e",
     "nubus_roles": [
       "udm:default-roles:organizational-unit-admin&udm:contexts:position=ou=ou1,dc=ucs,dc=test"
     ],
     "nubus_id": "4f0fdab5-2979-4b25-87b7-5ecdf623547e",
     "nubus_federated_account": true
   }

If the ``nubus_roles`` claim is missing, verify the role mapping configuration
in the upstream IDP or the group-to-role mapping in Nubus Keycloak.
