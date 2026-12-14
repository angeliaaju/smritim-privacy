# Smritim Privacy Review Checklist

This checklist is a practical engineering aid for reviewing changes that may touch patient medication-adherence or symptom-reporting workflows. It is not a legal assessment, privacy notice, security certification, or statement of regulatory compliance.

## Before a change

- [ ] Identify the user workflow and the purpose for each data element involved.
- [ ] Confirm that the data collected is necessary for that purpose.
- [ ] Identify which roles can view, create, modify, export, or delete the data.
- [ ] Check whether the change introduces a new processor, external service, analytics event, or data transfer.
- [ ] Review retention and deletion expectations for any newly stored data.

## During implementation

- [ ] Keep secrets and populated environment files out of source control.
- [ ] Avoid placing health-related or directly identifying information in application logs.
- [ ] Ensure access checks are enforced by the backend, not only by the client interface.
- [ ] Protect data in transit and at rest using the controls configured for the target environment.
- [ ] Use synthetic or approved test records in development, screenshots, and test fixtures.
- [ ] Ensure error messages do not expose sensitive records, credentials, or internal configuration.

## Before release

- [ ] Test role boundaries and unauthorized-access paths.
- [ ] Review API responses for unnecessary personal or health-related fields.
- [ ] Review logging, analytics, crash reporting, and third-party integrations.
- [ ] Confirm retention, deletion, access-request, and incident-response procedures with the responsible owner.
- [ ] Obtain the required privacy, security, clinical, and legal reviews for the deployment context.
- [ ] Document unresolved risks and assign an owner before release.

## Reporting a concern

Do not publish personal or health-related information, credentials, or exploitable security details in a public issue. Contact the repository maintainer through an appropriate private channel.

## Important scope note

Completing this checklist does not establish compliance with any law or standard. Requirements depend on the deployment, data flows, organizational responsibilities, and applicable jurisdiction. The project must be reviewed by qualified privacy, security, clinical, and legal stakeholders before real patient data is used.
