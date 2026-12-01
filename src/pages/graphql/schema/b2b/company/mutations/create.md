---
title: createCompany mutation
description: The createCompany mutation creates a company at the request of either a customer or a guest. The company definition includes the first name, last name, and...
keywords:
  - B2B
---

<Fragment src="/_includes/commerce-only.md"/>

# createCompany mutation

The `createCompany` mutation creates a company at the request of either a customer or a guest. The company definition includes the first name, last name, and email address of the company administrator. The email address assigned to the account cannot already exist in the system. Therefore, a customer attempting to create a company cannot use the same email address they used to log in to the storefront.

The company administrator cannot log in or perform additional company-related tasks until an administrator approves the request to create a company.

## Syntax

```graphql
mutation {
  createCompany(
    input: CompanyCreateInput!
  ) {
    CreateCompanyOutput
  }
}
```

## Reference

The `createCompany` reference provides detailed information about the types and fields defined in this mutation.

* [Adobe Commerce as a Cloud Service](/reference/graphql/saas/mutations.md#createcompany)

* [On-Premises/Cloud](/reference/graphql/latest/mutations.md#createcompany)

## Create a company as a guest

The following call creates a company on behalf of a guest.

**Request:**

```graphql
mutation {
  createCompany(input: {
    company_name: "TestCo"
    company_email: "tgarofalo@example.com"
    company_admin: {
      email: "tgarofalo@example.com"
      firstname: "Taina"
      lastname:"Garofalo"
    }
    legal_name: "TestCo Inc."
    legal_address: {
      street: [
        "100 Big Oak Tree Dr"
      ]
      city: "San Francisco"
      region: {
        region_code: "CA"
      }
      postcode: "99999"
      country_id: US
      telephone: "555 867-5309"
    }
  }){
    company {
      id
      name
      company_admin {
        email
        firstname
        lastname
      }
      legal_address {
        street
        city
        region {
          region_code
          region_id
        }
        postcode
        telephone
      }
    }
  }
}
```

**Response:**

```json
{
  "data": {
    "createCompany": {
      "company": {
        "id": "MQ==",
        "name": "TestCo",
        "company_admin": {
          "email": "tgarofalo@example.com",
          "firstname": "Taina",
          "lastname": "Garofalo"
        },
        "legal_address": {
          "street": [
            "100 Big Oak Tree Dr"
          ],
          "city": "San Francisco",
          "region": {
            "region_code": "CA",
            "region_id": 12
          },
          "postcode": "99999",
          "telephone": "555 867-5309"
        }
      }
    }
  }
}
```

## Create a company with address book settings

<Fragment src="/_includes/saas-only.md"/>

The optional `config` input applies company address book settings when the company is created. It accepts the same fields as the [`updateCompanyConfig` mutation](update-company-config.md):

* `address_book_enabled` - Enables the company address book.
* `custom_shipping_address_enabled` - Allows custom shipping addresses to be entered at checkout when the company address book is enabled.

If `address_book_enabled` is `false`, the custom shipping address setting is also disabled, regardless of the `custom_shipping_address_enabled` value. If you omit `config`, both settings are disabled.

Like the rest of the `createCompany` mutation, the `config` input does not require a customer token or company permission. The company and its configuration are saved together. If the configuration cannot be saved, the company and the company administrator account are not created. To change the configuration of an existing company, use the [`updateCompanyConfig` mutation](update-company-config.md).

The `config` input is disabled by default. To enable it, go to **Stores** > Settings > **Configuration** > **Customers** > **Company Configuration** > **General** and set **Allow Company Configuration on Storefront Registration** to **Yes**. This field appears only when **Allow Company Registration from the Storefront** is set to **Yes**. If the `config` input is not enabled, requests that include it fail before the company is created.

To check whether the `config` input is enabled for a store, query the `allow_config_update_on_company_registration` field of the [`storeConfig` query](../../../store/queries/store-config.md#query-a-stores-company-registration-configuration).

The following call creates a company with the company address book and custom shipping addresses enabled.

**Request:**

```graphql
mutation {
  createCompany(input: {
    company_name: "Example Company"
    company_email: "company@example.com"
    company_admin: {
      email: "admin@example.com"
      firstname: "Jane"
      lastname: "Doe"
    }
    legal_name: "Example Company Inc."
    legal_address: {
      street: [
        "123 Main Street"
      ]
      city: "Austin"
      region: {
        region_code: "TX"
      }
      postcode: "78701"
      country_id: US
      telephone: "555-555-5555"
    }
    config: {
      address_book_enabled: true
      custom_shipping_address_enabled: true
    }
  }){
    company {
      id
      name
      config {
        address_book_enabled
        address_book_custom_shipping_address_enabled
      }
    }
  }
}
```

**Response:**

```json
{
  "data": {
    "createCompany": {
      "company": {
        "id": "MQ==",
        "name": "Example Company",
        "config": {
          "address_book_enabled": true,
          "address_book_custom_shipping_address_enabled": true
        }
      }
    }
  }
}
```

## Errors

<Fragment src="/_includes/saas-only.md"/>

| Error | Description |
| --- | --- |
| `Company configuration cannot be set during company registration.` | The request includes the `config` input, but **Allow Company Configuration on Storefront Registration** is set to **No**. |
| `The company could not be created because the company configuration could not be saved.` | The company configuration could not be saved, so the company was not created. |

## Related topics

*  [updateCompany mutation](update.md)
*  [updateCompanyConfig mutation](update-company-config.md)
