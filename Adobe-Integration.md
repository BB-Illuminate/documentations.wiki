## Adobe Integration

illuminate's integration with Adobe is configured by using the following data:

- API Key
- Client Secret
- JWT Payload
- Target Profile
- Global Company ID

These are the instructions provided to users setting up the integration:

illuminate integrates with Adobe accounts that have A4T!

Pull test data into illuminate from Adobe, quickly tying data to rich case study content. This paints the full picture of a test - from hypothesis and screenshots to the final report and customer insights. Here are the instructions:

1. Login to Adobe IO Console - https://www.adobe.io/
2. Create a new API Key for Adobe Analytics using the illuminate-provided public key. Make sure you set up using the "Service Account Integration" type.
3. After creating, click "Services" and add "Adobe Target" and select the appropriate product profile. It is often "Default Workspace."
4. Once this is completed, please enter the following information:
API Key
Client Secret
JWT Payload (found on the JWT tab for the integration)
Target Profile
Global Company ID

<small>To view this information live or access your downloadable key, please refer to the illuminate Integrations section within the Settings menu.</small>

---

After the configuration, users are able to create experiments by importing them from Adobe target.


For that purpose, illuminate uses the following data from the API:

- target_state
- reporting_type
<br />
<br />

For reports illuminate uses the following fields:
- analytics.reportSuite
<br />
<br />


Related to experiences we use the following field on each experience

- target_name
- visitor_percentage
- experience_local_id
<br />
<br />

When reporting, illuminate will save on our database all content present on the field "metrics" for the experiment using the following data:

- metricLocalId
- name
- totals[visitor][totals][entries]
- totals[visit][totals][entries]

The user may also select the desired counting methodology.

---

## Privacy

illuminate does not save any personally identifiable information (PII). illuminate does not save any user IPs or user IDs. The purpose of the Adobe integration is to pull in the aggregate metrics from a test for the user's ease of use. No user level data is collected.