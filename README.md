# Jira REST API — Postman Collection

A small Postman collection containing an example request to create a Jira issue through the Jira Cloud REST API.

## Included request

- **Method:** `POST`
- **Endpoint:** `/rest/api/3/issue`
- **Purpose:** Create a Jira issue with a project key, summary, description, and issue type.

## Import

1. Download `New Collection.postman_collection.json`.
2. Open Postman and choose **Import**.
3. Select the downloaded collection.
4. Configure the variables and authentication before sending the request.

## Authentication and configuration

Do not commit Jira API tokens, passwords, or personal credentials to source control.

The collection should use Postman variables for credentials (for example, `{{JIRA_EMAIL}}` and `{{JIRA_API_TOKEN}}`) and a configurable Jira base URL. Set the values locally in a Postman environment or secret/variable store. Never put real credentials in this repository.

If a real token was previously committed, deleting it from the latest file is not sufficient: revoke or rotate it in Atlassian, then review the repository's commit history for exposed secrets.

## Notes

- Replace the example project key and issue details with values from a Jira project you are authorized to access.
- The Jira account must have permission to create issues in the target project.
- A successful response normally returns the created issue identifier and key; verify the result in Jira.

## License

No license has been specified. All rights remain with the respective rights holders unless a license is added.
