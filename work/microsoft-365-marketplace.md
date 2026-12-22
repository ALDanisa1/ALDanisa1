# Microsoft 365 integration and Marketplace preview

**Microsoft Graph · SharePoint · Entra ID · Partner Center**

Connecting an app to Microsoft 365 and preparing it for a Marketplace preview are different jobs. An offer can be configured while the signed-in application experience still needs to be tested.

## Microsoft 365 integration

I worked on document workflows that connect the application to Microsoft Graph and SharePoint. I also investigated onboarding cases where a user could sign in but couldn't load a workspace. That distinction matters: getting through sign-in doesn't prove the application can read the storage it needs.

## Marketplace preparation

I worked on the development SaaS offer in Partner Center, including its technical configuration and preview audience. The offer was being prepared for preview; this is not a claim that it launched publicly, passed certification, or completed the full customer purchase flow.

```mermaid
flowchart LR
  A["Configure the draft SaaS offer"] --> B["Define the preview audience"]
  B --> C["Plan a test with an authorised user"]
  C --> D["Check sign-in and workspace access separately"]
```

The diagram shows how I separate offer setup from application readiness. It is not evidence that every test passed.

No account or tenant identifiers, offer details, client content, credentials or internal code are included.

[← Back to Explore my work](https://github.com/ALDanisa1/ALDanisa1#explore-my-work)
