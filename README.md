# WhatsApp Lead Automation in n8n

I built the original workflow to handle incoming WhatsApp leads with n8n, Claude and GoHighLevel. It retrieves or creates a CRM contact, uses conversation history to draft a reply, and hands the result back to the messaging workflow.

This portfolio version preserves that sequence using fictional contact records. It accepts an inbound WhatsApp-style event through a webhook, looks up demo contact context, and previews the planned CRM action and reply. It makes no live CRM updates and sends no WhatsApp messages. The AI instructions were rewritten for this demo.

## Run the demo

1. Import `whatsapp-workflow.json` into n8n.
2. Open **WhatsApp Event Webhook** and select **Listen for test event**. Copy the test URL.
3. POST the following sample, replacing the URL with your test URL if needed. Fixture mode requires no API credentials.

```bash
curl -X POST http://localhost:5678/webhook-test/whatsapp-lead-demo \
  -H 'Content-Type: application/json' \
  -d '{"direction":"inbound","contactId":"demo-contact-001","message":"Can you tell me more about onboarding?"}'
```

```json
{
  "status": "preview",
  "contactId": "demo-contact-001",
  "crmAction": "update_existing_contact",
  "reply": "Thanks for following up. What would you like to know about onboarding?",
  "mode": "fixture"
}
```

Try a different fictional contact ID to see the planned `create_contact` action. Use `"direction":"outbound"` to see the event ignored.

## Optional Claude preview

Set up your own Anthropic credential in the **Claude Chat Model** node, select a model available to your account, then set `enableClaude` to `true` in **Normalize WhatsApp Event**. The Claude branch uses the same fictional contact context and only returns a preview. Use synthetic input when testing.
