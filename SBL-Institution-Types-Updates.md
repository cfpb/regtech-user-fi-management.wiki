- `GET v1/institutions/{lei}/types/sbl` - returns SBL institution types for the institution with version number:
  ```json
  {
    "version": 56,
    "data": [
      {
        "sbl_type": {
          "id": "13",
          "name": "Other"
        },
        "details": "Test Type"
      },
      {
        "sbl_type": {
          "id": "2",
          "name": "Minority depository institution"
        },
        "details": null
      },
      {
        "sbl_type": {
          "id": "3",
          "name": "Credit union"
        },
        "details": null
      }
    ]
  }
  ```

- `PUT v1/institutions/{lei}/types/sbl` with the following payload updates the SBL institution types for the institution, and returns the same response as the `GET` as shown above:
  ```json
  {
    "sbl_institution_types":
    [
      {"id": "3"},
      {"id": "2"},
      {"id": "13", "details": "Test Type"}
    ]
  }
  ```
  - payload to update SBL institution types is flexible enough to allow the elements in the list to be `str`, object with only `id` field, or the full object with `id`, and `details` fields:
    ```json
      {
      "sbl_institution_types":
      [
        "3",
        {"id": "2"},
        {"id": "13", "details": "Test Type"}
      ]
    }
    ```