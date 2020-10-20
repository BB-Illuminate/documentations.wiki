## Adobe Integration

Adobe integration is configured by using the following data:=

- API Key
- Client Secret
- JWT Payload
- Target Profile
- Global Company ID

<small>For more information on how to fill these fields, please refer to the illuminate integrations section.</small>

---

After the configuration, you will be able to create experiments importing then from Adobe target.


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

Now talking about reports, illuminate will save on our database all content present on the field "metrics" for the experiment using the following data:

- metricLocalId
- name
- totals[visitor][totals][entries]
- totals[visit][totals][entries]

And possible the same field with the selected counting methodology

---

## Privacy

In illuminate, we respect your client's privacy, and we will not save any identifying information from your account such as users IP's, user ID, Eloqua id, or anything that would be inappropriate