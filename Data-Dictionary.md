# Data Dictionary

This describes how data is stored within the PDM's persistent object model, as stored in the backend database.

As ActiveRecord objects, all records include a `created_at` time and an `updated_at` time in addition to the fields listed below. The field names are both the Ruby object property names and the database column names.

The tables below show the properties within the Ruby objects. The database columns will instead be the property name with an `_id` added to the end, which is a foreign key to the associated table.

## FHIR Records

Objects that represent FHIR records for the most part all contain the same set of properties:

| Property    | Type    | Nil? | Description
|-------------|---------|------|------------------
| profile     | Profile | No   | The profile the record belongs to
| resource_id | string  | No   | The [FHIR Resource ID](https://www.hl7.org/fhir/resource-definitions.html#Resource.id)
| resource    | JSON    | Yes  | The FHIR record as a JSON object
| version     | string  | Yes  | version

Objects that represent FHIR records are:

| Name                     | FHIR Documentation
|--------------------------|----------
| AllergyIntolerance       | [FHIR definition](https://www.hl7.org/fhir/allergyintolerance.html)
| CarePlan                 | [FHIR definition](https://www.hl7.org/fhir/careplan.html)
| Claim                    | [FHIR definition](https://www.hl7.org/fhir/claim.html)
| Condition                | [FHIR definition](https://www.hl7.org/fhir/condition.html)
| Coverage                 | [FHIR definition](https://www.hl7.org/fhir/coverage.html)
| Document                 | ???
| Encounter                | |
| ExplanationOfBenefit     | [FHIR definition](https://www.hl7.org/fhir/explanationofbenefit.html)
| Goal                     | |
| Immunization             | |
| MedicationAdministration | |
| MedicationOrder          | |
| MedicationRequest        | |
| MedicationStatement      | |
| Observation              | |
| OperationOutcome         | |
| OperationalOutcome       | |
| Practitioner             | |
| Procedure                | |


# active_storage_attachments

Table used by Rails' [ActiveStorage](https://github.com/rails/rails/tree/5-2-stable/activestorage) to allow files to be attached to ActiveRecord objects.

# active_storage_blobs

Table used by Rails' [ActiveStorage](https://github.com/rails/rails/tree/5-2-stable/activestorage) to allow files to be attached to ActiveRecord objects.

# AllergyIntolerance

Stores a [FHIR AllergyIntolerance](https://www.hl7.org/fhir/allergyintolerance.html) record.

# AuditLog

Stores a record of user events. Every time a user access the system, a record of this is recorded as an AuditLog via the `update_log` method within the `ApplicationController`. (It's added as a `before_action` so it runs before every action within the Rails app.)

| Property       | Type     | Nil? | Description
|----------------|----------|------|------------------
| requester_info | string   | No   | The user ID or `N/A` if unknown
| event          | string   | No   | Always the string `event` at present
| event_time     | datetime | No   | When the event happened
| description    | string   | No   | Currently the name of the controller followed by the action being invoked

# CarePlan

Stores a [FHIR CarePlan](https://www.hl7.org/fhir/careplan.html) record.

# Claim

Stores a [FHIR Claim](https://www.hl7.org/fhir/claim.html) record.

# Client

Defines clients - that is, third party clients that can utilize the PDM as an API client.

| Property               | Type   | Nil? | Description
|------------------------|--------|------|------------------
| name                   | string | No   | ?
| type                   | string | No   | ?
| base_endpoint          | string | Yes  | ?
| token_endpoint         | string | Yes  | ?
| authorization_endpoint | string | Yes  | ?
| default_scopes         | string | Yes  | ?
| client_id              | string | Yes  | ?
| client_secret          | string | Yes  | Client's API token

# Condition

Stores a [FHIR Condition](https://www.hl7.org/fhir/condition.html) record.

# Coverage

Stores a [FHIR Coverage](https://www.hl7.org/fhir/coverage.html) record.

# DataReceipt

One of the original goals of the Health Data Manager project (subsequently renamed Patient Data Manger) was to demonstrate the concept of a Health Data Receipt. This table represents that concept.

| Property       | Type     | Nil? | Description
|----------------|----------|------|------------------
| profile_id     | Profile  | No   | The id of the profile that data belongs too
| provider_id    | Provider | No   | The id of the provider that data came from
| data_type      | string   | No   | The type of data that contained in the receipt (fhir, fitbit ...)
| data           | JSON     | No   | The json payload of the data
| processed      | boolean  | Yes  | Has the data been processed and incorporated into the profile
| processed_time | datetime | Yes  | When was it processed

# Device

Stores a [FHIR Device](https://www.hl7.org/fhir/device.html) record.

# Document

??? (May be a pre-FHIR 4 relic)

# Encounter

Stores a FHIR Encounter record.

# ExplanationOfBenefit

Stores a [FHIR ExplanationOfBenefit](https://www.hl7.org/fhir/explanationofbenefit.html) record.

# Goal

A FHIR Goal record.

# Immunization

A FHIR Immunization record.

# MedicationAdministration

A FHIR MedicationAdministration record.

# MedicationOrder

A FHIR MedicationOrder record.

# MedicationRequest

A FHIR MedicationRequest record.

# MedicationStatement

A FHIR MedicationStatement record.

# OauthAccessGrant

This table is part of the Doorkeeper OAuth2 gem.

# OauthAccessToken

This table is part of the Doorkeeper OAuth2 gem.

# OauthApplication

This table is part of the Doorkeeper OAuth2 gem.

# Observation

A FHIR Observation record.

# OperationOutcome

A FHIR OperationOutcome record.

# OperationalOutcome

A FHIR OperationalOutcome record.

# Practitioner

A FHIR Practitioner record.

# Procedure

A FHIR Procedure record.

# ProfileProvider

Maps providers and profiles together. A profile can have data that comes from multiple providers, and a provider can provide data for multiple profiles.

| Property      | Type     | Nil? | Description
|---------------|----------|------|------------------
| profile       | Profile  | No   | The profile
| provider      | Provider | No   | The provider
| subject_id    | string   | Yes  | The ID of the subject at the providers site
| access_token  | string   | Yes  | The current access token to request data with from the site
| refresh_token | string   | Yes  | The refresh token for the site to obtain updated access_tokens
| last_sync     | datetime | Yes  | The last time the data for the profile was linked from the provider
| scopes        | string   | Yes  | The scopes that have been granted to access the subjects information at the site
| expires_at    | integer  | Yes  | The time the current token expires and requires a refresh

# Profile

A profile belonging to a user. A profile represents a patient, which may or may not be the user the profile belongs to.

| Property      | Type     | Nil? | Description
|---------------|----------|------|------------------
| user          | User     | No   | The user account that owns this profile
| patient_id    | UUID     | No   | Is this the UUID of a patient defined in FHIR or something we generate locally?
| name          | string   | No   | Profile nickname as shown in the UI
| first_name    | string   | Yes  | Patient's first name
| last_name     | string   | Yes  | last_name
| gender        | string   | Yes  | gender
| dob           | date     | Yes  | dob
| middle_name   | string   | Yes  | middle_name
| street        | string   | Yes  | street
| city          | string   | Yes  | city
| state         | string   | Yes  | state
| zip           | string   | Yes  | zip
| relationship  | string   | Yes  | relationship
| telephone     | string   | Yes  | telephone
| telephone_use | string   | Yes  | telephone_use

# ProviderApplication

Many-to-many mapping table for providers to applications. Applications are [Doorkeeper](https://github.com/doorkeeper-gem/doorkeeper) applications and stored in oauth_application.

| Property    | Type        | Nil? | Description
|-------------|-------------|------|------------------
| provider    | Provider    | No   | The provider
| application | Application | No   | The application

# Provider

A provider - a medical institution or other source of patient records.

| Property               | Type     | Nil? | Description
|------------------------|----------|------|------------------
| parent                 | Provider | Yes  | An optional parent provider
| parent_id              | integer  | Yes  | Why integer and not bigint? Is the key type different for providers?
| provider_type          | string   | No   | ?
| name                   | string   | No   | Human readable name
| description            | string   | No   | Human readable description
| base_endpoint          | string   | Yes  | The base endpoint for the providers API
| token_endpoint         | string   | Yes  | The endpoint to obtain tokens from
| authorization_endpoint | string   | Yes  | The authorization endpoint for the provider
| scopes                 | string   | Yes  | The default scopes to request access for for the provider
| client_id              | string   | Yes  | The OAuth client id used to access the site
| client_secret          | string   | Yes  | The OAuth secret used to access the site
| street                 | string   | Yes  | Street portion of their street address
| city                   | string   | Yes  | City portion of their street address
| state                  | string   | Yes  | State portion of their street address
| zip                    | string   | Yes  | ZIP portion of their street address
| logo                   | string   | Yes  | Logo (base 64 encoded image?)

# ResourceHistory

Previous versions of Resources? It's unclear why this exists and it has no associated model.

| Property                  | Type        | Nil? | Description
|---------------------------|-------------|------|------------------
| resource                  | Resource    | Yes  | The associated resource (?)
| provider                  | Provider    | No   | The provider that generated the resource
| data_receipt              | DataReceipt | No   | The associated DataReceipt
| resource_type             | string      | No   | The FHIR resource type
| provider_resource_id      | string      | No   | The id of the resource at the providers site
| provider_resource_version | string      | No   | The version of the resource at the providers site
| fhir_version              | string      | No   | FHIR version?
| merged                    | boolean     | No   | Has the resource been merged into the profile
| boolean                   | boolean     | No   | NOT USED -- I believe this is extraneous cruft from poor migration definition
| resource                  | JSON        | Yes  | JSON blob of the resource
| jsonb                     | JSON        | Yes  | NOT USED -- I believe this is extraneous cruft from poor migration definition

# Resource

A FHIR resource. This is the "master" copy of a given resource.

Note: despite the existence of the User property, the Ruby model does not use it. It's unclear why it exists.

| Property                   | Type        | Nil? | Description
|----------------------------|-------------|------|------------------
| user_id                    | bigint      | Yes  | Unused?
| profile                    | Profile     | No   | The profile this resource is for
| provider                   | Provider    | No   | The provider that generated the resource
| data_receipt               | DataReceipt | No   | The associated DataReceipt
| resource_type              | string      | No   | The FHIR resource type
| provider_resource_id       | string      | No   | The FHIR resource's ID
| provider_resource_version  | string      | No   | The FHIR resource's [versionId](https://www.hl7.org/fhir/resource-definitions.html#Meta.versionId), if provided
| data_specification_version | string      | No   | "TODO" - never set
| merged                     | boolean     | No   | Flag indicating if this resource was merged with other profile data
| boolean                    | boolean     | No   | NOT USED -- I believe this is extraneous cruft from poor migration definition
| resource                   | JSON        | Yes  | The FHIR record's JSON
| jsonb                      | JSON        | Yes  | NOT USED -- I believe this is extraneous cruft from poor migration definition


# UploadedDocument

Used to attach a document to a profile.

| Property      | Type     | Nil? | Description
|---------------|----------|------|------------------
| profile       | Profile  | Yes  | The associated profile
| document      | Document | Yes  | The associated document

# User

Describes individual user accounts within the system.

| Property               | Type     | Nil? | Description
|------------------------|----------|------|------------------
| first_name             | string   | No   | User's first name
| last_name              | string   | No   | User's last name
| email                  | string   | No   | User's email address
| encrypted_password     | string   | No   | Part of Devise: Hashed password
| reset_password_token   | string   | Yes  | Part of Devise: if the user has used the password reset feature, the token emailed to them
| reset_password_sent_at | datetime | Yes  | Part of Devise: when the reset token was sent
| remember_created_at    | datetime | Yes  | Part of Devise: when the user's session was created
| sign_in_count          | integer  | No   | Part of Devise
| current_sign_in_at     | datetime | Yes  | Part of Devise
| last_sign_in_at        | datetime | Yes  | Part of Devise
| current_sign_in_ip     | string   | Yes  | Part of Devise
| last_sign_in_ip        | string   | Yes  | Part of Devise