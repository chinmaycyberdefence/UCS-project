.. SPDX-FileCopyrightText: 2025-2026 Univention GmbH
.. SPDX-License-Identifier: AGPL-3.0-only

.. _jit-auth:

***************************
Just-in-Time authentication
***************************

Just-in-Time authentication is a add-on to the delegative administration feature.
Its benefits are only realized in combination with the previously defined roles for delegative authorization.

The goal is to operate administrative and managed accounts (user accounts) in separate directory services.
This creates a clear separation:

* The accounts to be managed reside in one directory service (Nubus)
* The administrative accounts reside in a second directory service (e.g., Nubus or Active Directory, from now on upstream IAM)

The accounts from the second directory service should have administrative access to the first directory service.
This not only complies with security best practices but also with the requirements of the BSI IT Baseline Protection:
Administrative identities should be managed separately and secured with enhanced protection.

.. _jit-auth-basic-idea:

Basic idea
==========

The technical basis for Just-in-Time authentication is a trust relationship between the Identity Provider (IDP) of Nubus and the IDP of the upstream IAM.

This allows authentication on Nubus with accounts from the upstream IAM.

Furthermore, Nubus needs information how to authorize the accounts.
The upstream IAM needs to provide this information in form of guardian role strings for delegative administration.
Nubus uses these roles in the UDM authorization for this session.

On a more technical level:

* UMC Single-sign-on with OIDC
* Redirect to Nubus Keycloak
* Select upstream IDP to logon with
* Authentication on upstream IDP
* Upstream IDP provides roles information in access token
* Redirect to UMC service
* UMC detects roles information in access token and set roles for the session
* User is logged on in UMC with the permission defined by the roles

In this scenario no user account is created in Nubus. Nubus accepts the authorization from the upstream IDP (because of the trust relationship) and authorizes the session with the information provided (roles).

During this process one non-user object is created in Nubus to ensure the traceability of changes, more information can be found in :ref:`jit-auth-data-protection`.

.. _jit-auth-technial-prerequisites:

Technical prerequisites
=======================

The technical requirements for Just-in-Time authentication are:

* UCS with Keycloak App
* UMC single-sing-in with OIDC
* Delegative Administration activated for UMC
* Some unique identifier in form of a UUID for user objects in the upstream IAM
* Guardian roles attribute in the user object in upstream IAM or some other
  data to map roles to user objects, see example in TODO
* Upstream IDP that supports OIDC
* Just-in-Time authentication only supported on the UCS system roles |UCSPRIMARYDN| and |UCSBACKUPDN|

.. _jit-auth-data-protection:

Information regarding data protection
=====================================

One important aspect of Just-in-Time authentication is that the administrative accounts have no representation in Nubus.
A login with the administrative accounts without the upstream IDP is not possible.
No data about the administrative account is permanently stored in Nubus, with one exception:

To ensure the traceability of changes Nubus stores the ID, that has to be provided by the upstream IAM, in form of an UDM object ``users/federated_account``.
However, this is not a real user object, it has no password or username, it is not something that can be used to authenticate to Nubus.
The main purpose of this object is to ensure uniqueness of the provided ID in Nubus and to block the value of this ID for future use.

Additionally, the Nubus IDP Keycloak stores a user object for these federated users, also without a password.
These user objects in Keycloak can be removed at any time and will be (re) created during the authentication with the upstream IDP.

The following information is sent from the upstream IAM to Nubus:

* An ID from the upstream IAM, permanently stored in Nubus
* Roles for authorization, used in the UMC session, not stored
* Optionally, a username as the display name in the UMC session, not stored

.. _jit-setup-nubus:

Setup in Nubus (UCS)
====================

As described in :ref:`da-limits` the UMC frontend dosn't yet support delegative administration.
Therefor we have to give all these administrative accounts from the upstream IDP some UMC permissions:

* Create a container object of type ``container/cn`` with the name ``federated_accounts`` at the position ``cn=univention,{ldap_base}`` in your LDAP directory.
* Create a ``policies/umc`` policy with ``udm-all`` as the allowed UMC operation set.
* Link this policy to the container ``federated_accounts``.

This container is used to store all the federated account objects and to give them UMC frontend permissions.

Additionally, you have to activate support for these federated accounts in the
LDAP server configuration on all your UCS LDAP servers:

.. code-block:: console
   :caption: Configure federated accounts
   :name: jit-setup-ldap-server

   $ ucr set ldap/authz-regexp/federated-accounts='yes'
   $ systemctl slapd restart

You also need to install the Keycloak app and to configure OIDC single sign-on
for UMC, :external+uv-manual:ref:`central-management-umc-login-single-sign-on-oidc`.

.. _jit-setup-trust:

Setup trust between Nubus IDP and upstream IDP
==============================================

The next step is to create the trust relationship between the Nubus Keycloak and the upstream IDP.

The exact configuration highly depends on your actual setup.
This documentation can only give a generic overview with a concrete example - our upstream IDP is also a Keycloak server and we will create a trust with OIDC.
For more information see :cite:t:`keycloak-identity-broker`.

All the following steps refer to the Keycloak Admin Console for
the necessary configuration.

First, you need to create an OIDC client in the upstream IDP.
This includes a ``User Attribute`` mapper to map
some ID user attribute to the claim ``nubus_id``, e.g. the ID could be the
``guid`` (AD) or ``univentionObjectIdentifier`` (Nubus) from the upstream IAM.

In the Nubus Keycloak, realm ucs,  we use this new client in the ``OpenID Connect
settings`` of our new OIDC identity provider. Additionally, we need the
following mappers:

``nubus_federated_account``
   A ``Hardcoded Attribute`` mapper to the user attribute
   ``nubus_federated_account`` with the value ``true``, to mark this user
   as "federated" for UMC.

``nubus_id``
   A ``Attribute Importer`` mapper to map the claim ``nubus_id`` the user attribute ``nubus_id`` with sync mode ``force``.

``username``
   A ``Username Template Importer`` mapper with the template
   ``${ALIAS}.${CLAIM.nubus_id}`` and target ``local``, meaning the username
   for user objects in the Nubus Keycloak for federated accounts will be
   the alias of the IDP configuration followed by the ID of the user (``myUpstreamIDP.4f0fdab5-2979-4b25-87b7-5ecdf623547e``).

And mappers to override some mandatory user attributes in Keycloak to send as
less information as possible from the upstream to the Nubus IDP:

``override_email``
  A ``Attribute Importer`` mapper to map the claim ``nubus_id`` the user attribute ``email`` with sync mode ``force``.

``override_lastname``
  A ``Attribute Importer`` mapper to map the claim ``nubus_id`` the user attribute ``lastName`` with sync mode ``force``.

``override_firstname``
  A ``Attribute Importer`` mapper to map the claim ``nubus_id`` the user attribute ``firstName`` with sync mode ``force``.

As you can see, we use the ``nubus_id`` for the users email attribute in Nubus Keycloak.
Primarily so that we don't need to send and store some email attribute from the upstream IDP.
Unfortunately this is not compatible with Keycloak's default validation for
email addresses. To make it work, we to need to ease the email validation in the **ucs**
realm. Please remove the ``email`` from the validations of the ``email`` attribute in
the ``User profile`` of the ``Realm settings``.

.. _jit-setup-umc-client:

Configure UMC OIDC client
=========================

Nubus automatically creates OIDC clients for UMC in the Keycloak realm ``ucs`` when
setting up single sign-on for UMC. For Just-in-Time authentication we need
additional mappers on **all** UMC OIDC clients:

``nubus_id``
   A ``User Attribute`` mapper to map the user attribute ``nubus_id`` to the claim ``nubus_id`` as json string.

``nubus_id_to_uid``
   A ``User Attribute`` mapper to map the user attribute ``nubus_id`` to the ``uid`` as json string.

``nubus_federated_account``
   A ``User Attribute`` mapper to map the user attribute ``nubus_federated_account`` to the claim ``nubus_federated_account`` as json boolean.

.. _jit-setup-assign-roles:

Assign roles in upstream IDP
============================

We have managed to setup the trust between the Nubus IDP and the upstream IDP
and with the help of various mappers UMC already gets some basic information
about the federated user.

What is missing is the roles attribute for authorization.

How to achieve this also depends on the actual use case and environment.

.. _jit-setup-assign-roles-direct:

Roles attribute in upstream IDP
-------------------------------

The guardian roles attribute is managed in the upstream IAM and the upstream
IDP already has a user attribute ``nubus_roles``. I this case we just need to
forward this information to UMC.

``Additional mapper for OIDC client in upstream IDP``
   We just map the ``nubus_roles`` user attribute with a ``User Attribute`` mapper to the claim ``nubus_roles`` as json string. Important, this is a multi value attribute.

``Additional mapper for OIDC identity provider in Nubus Keycloak``
   A ``Attribute Importer`` to import the claim ``nubus_roles`` to the user attribute ``nubus_roles``.

``Additional mapper for all UMC OIDC clients``
   And a new ``User Attribute`` mapper to map the user attribute ``nubus_roles`` to the claim ``nubus_roles`` as a multi value json string.

In this scenario - during the login - the upstream IDP fetches ``nubus_roles``
from the upstream IAM, passes this information to the Nubus IDP and to UMC in
the ``nubus_roles`` claim.


.. _jit-setup-assign-roles-groups:

Roles mapped by group membership in upstream IDP
------------------------------------------------

In reality a ``nubus_roles`` user attribute in the upstream IDP will rarely be the case as this requires a schema extension in the upstream IAM.
Another approach is to map group memberships in the upstream IAM to guardian roles in the Nubus IDP.

In this scenario the upstream IDP has user and group objects and users are
assigned to groups that represent guardian roles.

Furthermore, for every group in the upstream IDP that represents a guardian
role, we have a group in the Nubus IDP, without the group membership information but with guardian roles in the groups attribute ``nubus_roles``.

.. code-block:: console
   :caption: Group structure
   :name: jit-group-structure

   Upstream IDP:
     User: manager-ou1 - Group membership: nubus_manager_ou1 - Path: /nubus_manager_ou1

   Nubus IDP:
     Group: upstream_nubus_manager_ou1 - Attributes: nubus_roles udm:default-roles:organizational-unit-admin&udm:contexts:position=ou=ou1,dc=ucs,dc=test

``Upstream IDP``
   1. We need a new client scope ``groups`` that includes a mapper ``groups`` of type ``Group Membership`` to the token claim ``groups``.
   2. In the ``Client scopes`` for the client, we use for the trust relationship, this scope has to be a default scope.

``Nubus IDP``
   1. A new client scope ``groups``.
   2. In the OIDC identity provider settings for the trust relationship, we need to add the scope ``groups`` to the list of scopes that is sent when asking the upstream IDP for authorization.
   3. And also in the identity provider settings, for every group in the upstream IDP that represents a guardian role, we need a ``Advanced Claim to Group`` mapper. This mapper adds users to the groups in the Nubus IDP, depending on the group membership in the upstream IDP.

      .. code-block:: console
         :caption: Advanced Claim to Group mapper
         :name: jit-group-mapper

         Name:               group_/nubus_manager_ou1
         Sync mode override: Force
         Mapper type:        Advanced Claim to Group
         claims Key:         groups
         claims Value:       /nubus_manager_ou1
         Group:              upstream_nubus_manager_ou1

   4. A new client mapper for all UMC clients. This mapper aggregates the ``nubus_roles`` from all the groups and provides the values in the claim ``nubus_roles``

      .. code-block:: console
         :caption: Nubus roles from groups mapper
         :name: jit-roles-from-groups-mapper

         Mapper Type:                 User Attribute
         Name:                        nubus_roles_from_groups
         User Attribute:              nubus_roles
         Token Claim Name:            nubus_roles
         Claim JSON Type:             String
         Multivalued:                 true
         Aggregate attribute values : true

What happens now during authentication is:

* UMC Login
* Nubus IDP sent request to upstream IDP, including the request for the ``groups`` scope
* Nubus IDP gets ``groups`` claim and the ``Advanced Claim to Group`` mapper adds to or removes the user from the groups
* The UMC client mapper aggregates all attributes roles values from the group and provide the ``nubus_roles`` to UMC for delegative administration

This is a very complicated setup. Best practice would be to have a definition
or configuration for which upstream group we create a group in the Nubus IDP
and which role this group should represent.

.. code-block:: console
   :caption: Configuration for groups mapper
   :name: jit-roles-from-group-example-config

   [
     {
       "upstream-group-name": "/nubus_manager_ou1",
       "group-name": "upstream_nubus_manager_ou1",
       "nubus-roles": "udm:default-roles:organizational-unit-admin&udm:contexts:position=ou=ou1,dc=ucs,dc=test",
     },
     {
       "upstream-group-name": "/nubus_manager_ou2",
       "group-name": "upstream_nubus_manager_ou2",
       "nubus-roles": "udm:default-roles:organizational-unit-admin&udm:contexts:position=ou=ou2,dc=ucs,dc=test",
     }
   ]

a script that creates these groups in the Nubus IDP with the ``nubus_roles`` attribute
and, for every group, the ``Advanced Claim to Group`` mapper in the identity provider settings.

.. _jit-test:

Test configuration and troubleshooting
======================================

Once this configuration is in place, you can test the Just-in-Time
authentication by logging in into the UMC with an account from the upstream
IAM:

* SSO (OIDC) login on UMC

* Not a direct login, but ``Or sign in with`` and your upstream IDP

* After authentication you should see the UMC UDM modules

* Open the Users module, depending on your role you can search, modify or create user objects

* The UMC server log :file:`/var/log/univention/management-console-server.log` logs the following message for every login with a federated user

  .. code-block:: console
     :caption: Example UMC log message for login with federated users
     :name: jit-log-message

     2026-03-07T07:58:57.007719+00:00  PROCESS \
       OIDC login federated user '4f0fdab5-2979-4b25-87b7-5ecdf623547e' with \
       roles ['udm:default-roles:organizational-unit-admin&udm:contexts:position=ou=ou1,dc=ucs,dc=test'] \
       pid=348275 logname=MAIN func=oidc.handle_federated_account:191 umcmodule=server requester_ip=10.205.2.83

.. _jit-test-faq:

FAQ
---

``Authentication does not work?``
   Authentication is done on the upstream IDP. Please consult the log files of
   the upstream IDP/IAM. Additionally, after successful authentication Nubus
   creates a ``users/federated_account`` UDM object. You can check if that was
   created with:

   .. code-block:: console

      $ udm users/federated_account list

      DN: univentionObjectIdentifier=4f0fdab5-2979-4b25-87b7-5ecdf623547e,cn=federated_accounts,cn=univention,{ldap_base}
      description: None
      preferred_username: None
      univentionObjectIdentifier: 4f0fdab5-2979-4b25-87b7-5ecdf623547e

``I don't have an modules available in UMC after authentication?``
   Please check the UMC policy for the ``federated_accounts`` container.
   You need a UMC policy linked to this container that allows all UDM modules in UMC, see
   :ref:`jit-setup-nubus`

   .. code-block:: console

      DN: cn=federated_accounts,cn=univention,{ldap_base}
      type: container/cn
      univentionPolicyReference: cn=organizational-unit-admins,cn=UMC,cn=policies,{ldap_base}

      DN: cn=organizational-unit-admins,cn=UMC,cn=policies,{ldap_base}
      type: policies/umc
      allow: cn=udm-all,cn=operations,cn=UMC,cn=univention,{ldap_base}

``Authorization in UMC does not work, i can't create/modify/search UDM objects?``
   Please check if the ``nubus_roles`` claim is correctly transferred to UMC.
   You can to this in the Keycloak Admin Console. Go to the UMC client in the
   ``ucs`` realm and click on ``Client scopes`` and ``Evaluate``. Enter the
   username in the ``Users`` input field and click on ``Generated user info``. The
   output most container the claims ``nubus_id``, ``nubus_federated_account``
   and ``nubus_roles`` with the desired values.

   .. code-block:: console

      {
        "sub": "b1010f66-2c19-4b32-8c89-2d861d0f085c",
        "uid": "4f0fdab5-2979-4b25-87b7-5ecdf623547e",
        "nubus_roles": [
          "udm:default-roles:organizational-unit-admin&udm:contexts:position=ou=ou1,dc=ucs,dc=test"
        ],
        "email_verified": true,
        "name": "4f0fdab5-2979-4b25-87b7-5ecdf623547e 4f0fdab5-2979-4b25-87b7-5ecdf623547e",
        "nubus_id": "4f0fdab5-2979-4b25-87b7-5ecdf623547e",
        "preferred_username": "oidc.4f0fdab5-2979-4b25-87b7-5ecdf623547e",
        "locale": "en",
        "given_name": "4f0fdab5-2979-4b25-87b7-5ecdf623547e",
        "family_name": "4f0fdab5-2979-4b25-87b7-5ecdf623547e",
        "nubus_federated_account": true,
        "email": "4f0fdab5-2979-4b25-87b7-5ecdf623547e"
      }
