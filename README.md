# SureDay for Claude

Get a brief of the tasks in your SureDay Desk department, find a task by title and read its current status from chat. You need a SureDay account with access to the department you want to connect.

## Connect

From the Plugins page in Claude, upload the plugin ZIP. For a private connector test, enter the HTTPS server URL in a new web connector. If asked for an OAuth client, choose your own client and enter `sureday-claude`. Leave the client secret empty. Choose Connect, sign in with your own SureDay account and select the department you would like the assistant to read. The server address is `https://suredaydesk.com/account/mcp` and the requested permission is `desk.tasks.read`.

## Try it

- “Give me a task brief for my connected SureDay department.”
- “Find tasks with ‘launch’ in the title.”
- “Open the launch checklist and tell me its status.”

The connection reads task details for the department you authorise. Chat answers may include task titles and statuses. You can review or change a task in SureDay Desk. To stop using the connection, disconnect your account in Claude.

## Help and support

Read the [SureDay connection guide](https://suredaydesk.com/account/mcp/help) for the customer setup steps. Contact the SureDay team through the [support form](https://suredayworks.com/contact/) or at support@suredayworks.com.

## Licence

The MIT licence covers the software and documentation distributed in this plugin bundle. See [LICENSE](LICENSE). Access to the hosted SureDay service and customer records follows the applicable service agreement and account permissions. Trademark rights in the SureDay name and brand marks are reserved.

## Privacy and terms

[Privacy](https://suredayworks.com/privacy/) · [Terms of service](https://suredayworks.com/terms/)
