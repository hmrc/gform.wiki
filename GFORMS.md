Welcome to the gform wiki!


Gform is a SaaS for authoring and running form submission journeys. The components and patterns used to author the journeys are compliant with the GOV.UK Design System.
 
This gform backend persists form templates in a mongo database.  It also persists incomplete form submissions in mongo forms collection.
   
When forms are submitted the submission data can be sent to any number of configured destinations. Additional destinations can be added as required and made available to all future forms.

The destinations that are currently supported are as follows.
- DMS queue as a PDF file
- DMS queue as an xml file for robotics to process
- API within HMRC core systems. Calls can be made via EIS - DES, HIP etc.
- Date Store as a json file containing all of the data in the submission (this can be configured with a json schema to define the contract between Gform and the conduming system)
- Info Archive as a PDF file
 
## Page validators

Section-level `validators` support top-level expressions in both `validIf` and
`errorMessage`. Their error messages may reference fields containing PII without
requiring `notPII: true`. Field-level error messages and field-level validators
retain their existing PII restrictions.

Each page validator must reference at least two distinct adjacent input fields on
the same page. A field may belong to only one validator on that page: duplicate
groups (regardless of `fieldIds` order) and partially overlapping groups are rejected.
Validation reports the first error, identifying the offending field ID or the
validator's 1-based position in that page's `validators` array. Errors distinguish
unknown fields, ineligible input fields, duplicate or shared field IDs, too few
fields, and non-adjacent fields.
The JSON schema permits a single `fieldId` so form processing can return the
cause-specific minimum-two-fields error.
`PageValidator.fieldIds` uses `NonEmptyList[FormComponentId]` internally; empty
arrays are rejected during JSON deserialization, while the JSON format remains
an array of field ID strings.

## License

This code is open source software licensed under the [Apache 2.0 License](http://www.apache.org/licenses/LICENSE-2.0.html).