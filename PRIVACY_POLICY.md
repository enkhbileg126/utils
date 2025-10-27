# Privacy Policy for Unitel Halloween Bot

**Last Updated:** October 27, 2025

## Introduction

This Privacy Policy describes how the Unitel Halloween Bot ("the Bot", "we", "our") collects, uses, and protects your information when you interact with our Microsoft Teams application.

## Information We Collect

### 1. User Information

When you use the Halloween Bot, we collect:

- **Microsoft Teams User ID** - Unique identifier assigned by Microsoft Teams
- **Display Name** - Your name as shown in Microsoft Teams
- **User Messages** - Text messages you send to the bot
- **Files/Images** - Photos you upload for Halloween art generation

### 2. Conversation Data

We store:

- Chat conversation history between you and the bot
- Timestamps of interactions
- Generated Halloween greetings and responses

### 3. Generated Content

- Halloween-themed images generated from your uploaded photos
- Personalized greeting messages

## How We Use Your Information

We use the collected information to:

- **Provide Bot Services** - Generate personalized Halloween greetings and art
- **Improve User Experience** - Maintain conversation context across multiple messages
- **Generate Content** - Create Halloween-themed images using AI (OpenAI DALL-E)
- **Analytics** - Monitor bot performance and usage patterns (via Langfuse)

## Data Storage and Security

### Storage Locations

- **Chat History** - Stored in PostgreSQL database (optional, can be disabled)
- **Generated Images** - Stored in AWS S3 (private-internal-images bucket)
- **Conversation Logs** - Monitored via Langfuse platform
- **Employee Data** - Stored in CSV format for name matching

### Security Measures

- Data is encrypted in transit (HTTPS/TLS)
- Database access is restricted by authentication credentials
- S3 images use presigned URLs with short expiration (30 seconds)
- Environment variables protect sensitive API keys

### Data Retention

- **Chat History** - Retained for the duration of the Halloween campaign (October 1 - November 15, 2025)
- **Generated Images** - Stored indefinitely in S3 (can be deleted upon request)
- **Conversation Logs** - Retained in Langfuse as per their data retention policy

## Third-Party Services

The Bot uses the following third-party services:

1. **Microsoft Teams** - Bot hosting platform
   - Privacy Policy: <https://privacy.microsoft.com/privacystatement>

2. **Google Cloud (Gemini AI)** - Conversational AI and greeting generation
   - Privacy Policy: <https://policies.google.com/privacy>

3. **OpenAI** - Image generation (DALL-E)
   - Privacy Policy: <https://openai.com/policies/privacy-policy>

4. **AWS S3** - Image storage
   - Privacy Policy: <https://aws.amazon.com/privacy/>

5. **Langfuse** - LLM monitoring and analytics
   - Privacy Policy: <https://langfuse.com/privacy>

## Your Rights

You have the right to:

- **Access** - Request a copy of your data stored by the Bot
- **Deletion** - Request deletion of your chat history and generated images
- **Correction** - Request correction of inaccurate personal data
- **Opt-Out** - Stop using the bot at any time by removing it from Teams

To exercise these rights, contact: [INSERT YOUR IT/PRIVACY CONTACT EMAIL]

## Data Sharing

We do NOT:

- Sell your personal information to third parties
- Share your conversation data with other users
- Use your data for purposes other than providing bot services

We MAY share data:

- With third-party AI providers (Google, OpenAI) for processing requests
- If required by law or legal process
- To protect the rights and safety of Unitel Group

## Children's Privacy

The Bot is intended for use by Unitel Group employees only. We do not knowingly collect information from individuals under 18 years of age.

## Changes to This Privacy Policy

We may update this Privacy Policy from time to time. Changes will be posted with an updated "Last Updated" date. Continued use of the Bot after changes indicates acceptance of the updated policy.

## Contact Information

For questions or concerns about this Privacy Policy, contact:

## Compliance

This Privacy Policy complies with:

- Mongolian Law on Personal Data Protection
- Microsoft Teams App Store policies
- GDPR principles (where applicable)

---

## Developer Information

**Developer:** Unitel Group
**Support Contact:** <nyambayar.u@unitel.mn>
**Website:** unitel.mn

## Consent

By using the Unitel Halloween Bot, you acknowledge that you have read and understood this Privacy Policy and consent to the collection, use, and storage of your information as described herein.
