---
title: Create & Explore Card Types in Teams
description: Learn about cards and card actions for conversational agents or bots in Teams, including hero, thumbnail, and Adaptive Cards.
ms.localizationpriority: high
ms.topic: reference
ms.date: 12/11/2026
---

# Types of cards

Adaptive, hero, list, connector card for Microsoft 365 Groups, receipt, sign in, and thumbnail cards and card collections are supported in conversational agents or bots for Microsoft Teams. Cards are structured message attachments that display rich content and actions. You can use [Teams SDK](../../teams-sdk-overview.md) to build conversational agents and send card attachments through bot messaging. The card types and features that Teams supports depend on where you use the card, as described in this article.

## Card types

| Card type | Description |
| --- | --- |
| [Adaptive Card](#adaptive-card) | This card is highly customizable and can contain any combination of text, speech, images, buttons, and input fields. |
| [Hero card](#hero-card) | This card typically contains a single large image, one or more buttons, and a small amount of text. |
| [List card](#list-card) | This card contains a scrolling list of items. |
| [Receipt card](#receipt-card) | This card provides a receipt to the user. |
| [Signin card](#sign-in-card) | This card enables your agent to prompt the user to sign in. |
| [Thumbnail card](#thumbnail-card) | This card typically contains a single thumbnail image, some short text, and one or more buttons. |
| [Card collections](#card-collections) | This card collection is used to return multiple items in a single response. |

## Create a hero card, thumbnail card, or Adaptive Card

To build a card, open the [Adaptive Card Designer](https://adaptivecards.microsoft.com/designer). Select **New card** to start from a template, then edit the card in the visual editor or in the JSON payload.

:::image type="content" source="../../assets/images/Cards/adaptive-card-designer-new-card.png" alt-text="Screenshot shows the Adaptive Card Designer with the option to create a new card.":::

## Features that support different card types

| Card type | Works in |
| --- | --- |
| Adaptive Card | Bots, message extension results, dialogs, outgoing webhooks and Workflows webhooks. Not supported in message extension previews. |
| Hero card | Bots, message extension previews and results, and outgoing webhooks and Workflows webhooks. Not supported in dialogs. |
| Thumbnail card | Bots, message extension previews and results, and outgoing webhooks and Workflows webhooks. Not supported in dialogs. |
| List card | Bots, outgoing webhooks and Workflows webhooks. Not supported in message extensions or dialogs. |
| Receipt card | Bots and Workflows webhooks. Not supported in message extensions, dialogs or outgoing webhooks. |
| Sign in card | Bots only. |

> [!NOTE]
>
> * Incoming Webhooks and connectors are separate delivery paths from Teams SDK bot messaging. The Incoming Webhooks and Connectors for Microsoft 365 Groups columns describe legacy connector-based support, not Workflows webhook support. Connector-based Incoming Webhooks were retired in May 2026; for current alternatives, see [Create and send actionable messages](../../webhooks-and-connectors/how-to/connectors-using.md).
>
> * The legacy Incoming Webhook guidance lists [**Action.OpenUrl**](https://adaptivecards.microsoft.com/?topic=Action.OpenUrl), [**Action.ShowCard**](https://adaptivecards.microsoft.com/?topic=Action.ShowCard), and [**Action.ToggleVisibility**](https://adaptivecards.microsoft.com/?topic=Action.ToggleVisibility) as supported actions, and excludes `Action.Submit`. Don't assume that `Action.Execute` or every feature in the Adaptive Card schema is supported through a webhook because it is available in bot messaging. For the legacy payload format, see [Send Adaptive Cards using an Incoming Webhook](../../webhooks-and-connectors/how-to/connectors-using.md#send-adaptive-cards-using-an-incoming-webhook).

## Common properties for all cards

> [!NOTE]
> Hero and thumbnail cards with multiple actions are automatically split into multiple cards in a carousel layout.

### Inline card images

Image properties differ between card formats. The following guidance and property table describe legacy card image objects, such as those in hero and thumbnail cards, rather than Adaptive Card `Image` elements.

The card can contain an inline image by including a link to the publicly available image. For better performance, host the image on a public content delivery network (CDN).

Images are scaled up or down in size to maintain the aspect ratio for covering the image area. Images are then cropped from the center to achieve the appropriate aspect ratio for the card.

Images must be at most 1024 × 1024 pixels and in PNG, JPEG, or GIF format. Animated GIF and SVG formats aren't supported.

The following table provides the properties of inline card images:

| Property | Type | Description |
| --- | --- | --- |
| url | URL | HTTPS URL to the image. |
| alt | String | Accessible description of the image. |

> [!NOTE]
> If a card includes an image URL that is redirected before the final image, the redirect in image URL is not supported. This occurs for images shared on the public cloud.

For Adaptive Cards, use the [`Image` element](https://adaptivecards.microsoft.com/?topic=Image) and its `altText` property, not the legacy image object's `alt` property. The Adaptive Card reference documents public URLs, Base64-encoded data URIs, and image sizing and fitting properties. It also lists SVG as a format, but schema support alone doesn't establish support in every Teams client or delivery path. Verify image formats in your target host and prefer public URLs for large images to avoid increasing the card payload size.

### Buttons

Buttons are shown stacked at the bottom of the card. Button text is always on a single line and is truncated if the text exceeds the button width. Any additional buttons beyond the maximum number supported by the card aren't shown.

For more information, see [card actions](~/task-modules-and-cards/cards/cards-actions.md).

### Card formatting

For more information on text formatting in cards, see [card formatting](~/task-modules-and-cards/cards/cards-format.md).

## Adaptive Card

An Adaptive Card is a customizable card that can contain any combination of text, speech, images, buttons, and input fields. To know more on adaptive cards, visit [Adaptive Cards](https://adaptivecards.microsoft.com/).

| Features | Support |
| -------- | ------- |
| Bots in Teams | Supported |
| Tabs | Not Supported |
| Message extensions | Supported |
| Connectors | Not Supported |

To explore Adaptive Card templates, see [Adaptive Card starter collection](design-effective-cards.md#adaptive-card-starter-collection).

> [!Note]
> Set `speak` to provide a spoken description of the card for accessibility. The [AdaptiveCard reference](https://adaptivecards.microsoft.com/?topic=AdaptiveCard) also documents its use as preview text in Teams Activity notifications, Mentions, and Followed threads. Verify the presentation in the Teams surfaces your app targets.
>Adaptive Card templates use expressions such as `${titleText}` to bind data to the card layout. Expand the template with your data before sending the resulting card payload through Teams SDK; sending a template as an attachment doesn't itself perform template expansion. For more information, see [Adaptive Cards Templating](/adaptive-cards/templating/).

### Support in Teams

**Schema version**

* Teams supports Adaptive Card features up to version 1.6 for bot-sent cards and action-based message extensions.
* Teams supports Adaptive Card features up to version 1.6 for other capabilities, such as cards sent by users (search-based message extensions and link unfurling) and dialogs.
* The Teams mobile app supports Adaptive Cards up to version 1.6. Cards that use schema versions later than 1.6 might not render correctly, or might have limited or inconsistent functionality, on mobile devices. For best results, use schema version 1.6 or earlier.

**Unsupported features**

* Positive or destructive action styling.
* File or image uploads.
* The `isEnabled` property for the `Action.Submit` type.

### Example of an Adaptive Card

:::image type="content" source="~/assets/images/cards/adaptivecard.png" alt-text="Screenshot shows an example of an Adaptive Card.":::

The following code shows an example of an Adaptive Card:

```json
{
  "contentType": "application/vnd.microsoft.card.adaptive",
  "content": {
    "$schema": "http://adaptivecards.io/schemas/adaptive-card.json",
    "type": "AdaptiveCard",
    "version": "1.0",
    "body": [
      {
        "type": "TextBlock",
        "text": "Publish Adaptive Card schema",
        "weight": "bolder",
        "size": "medium"
      }
    ],
    "actions": [
      {
        "type": "Action.Submit",
        "title": "OK"
      }
    ]
  }
}
```

Template expansion is separate from the client-side dynamic properties described as Preview in the [Adaptive Cards release history](https://adaptivecards.microsoft.com/?topic=release-history). Don't assume those preview features are available in every Teams host.

### Adaptive Cards best practices

Adaptive Cards must not display a horizontal scroll. To avoid horizontal scrolls, don't specify a fixed width. Test full-width Adaptive Cards in narrow form factors, such as mobile and meeting side panels, to make sure content isn't truncated.

**ColumnSets**

* Avoid ColumnSets with more than three columns.
* Don't use an explicit pixel width on more than one column in the set.
* If you use an explicit width, don't make the column wider than one-fourth of the narrowest possible card width, such as a card in the meeting chat pane or in Microsoft 365 Copilot. In general, about 48 pixels is the maximum explicit width to use, although there may be exceptions depending on the scenario.

**Images**

* In a ColumnSet with more than one column, set the size of the column that contains the image rather than the image itself, and set the image size to `auto` or `stretch`.
* If the image isn't in a ColumnSet, it's generally best to set its size to `auto` or `stretch`.
* If you use an explicit pixel width, make sure it doesn't exceed three-fourths of the narrowest card width.
* If you use explicit pixel sizing, set either the width or the height, not both, so the image keeps its aspect ratio. In general, set only the width, although there might be exceptions depending on the scenario.

Your agent can mention tags in an Adaptive Card posted in supported standard channels. Tag mentions aren't supported in shared or private channels. For more information, see [Tag mention](../../bots/how-to/conversations/channel-and-group-conversations.md#tag-mention).

### Teams SDK resources:

* [Building Adaptive Cards in C#, TypeScript, and Python](build-with-teams-sdk.md)
* [Executing Actions](executing-actions.md)

## Hero card

A hero card typically contains a single large image, one or more buttons, and text.

| Features | Support |
| -------- | ------- |
| Bots in Teams | Supported |
| Message extensions | Supported |
| Connectors | Not Supported |

### Properties of a hero card

The following table provides the properties of a hero card:

| Property | Type | Description |
| --- | --- | --- |
| title | Rich text | Title of the card. Maximum two lines. |
| subtitle | Rich text | Subtitle of the card. Maximum two lines. |
| text | Rich text | Text appears under the subtitle. For formatting options, see [card formatting](~/task-modules-and-cards/cards/cards-format.md). |
| images | Array of images | Image displayed at the top of the card. Aspect ratio 16:9. |
| buttons | Array of action objects | Set of actions applicable to the current card. Maximum six. |
| tap | Action object | Activated when the user taps on the card itself. |

### Example of a hero card

:::image type="content" source="../../assets/images/Cards/hero.png" alt-text="Screenshot shows an example of a hero card.":::

The following code shows an example of a hero card:

```json
{
   "contentType": "application/vnd.microsoft.card.hero",
   "content": {
     "title": "Seattle Center Monorail",
     "subtitle": "Seattle Center Monorail",
     "text": "The Seattle Center Monorail is an elevated train line between Seattle Center (near the Space Needle) and downtown Seattle. It was built for the 1962 World's Fair. Its original two trains, completed in 1961, are still in service.",
     "images": [
       {
         "url":"https://upload.wikimedia.org/wikipedia/commons/thumb/4/49/Seattle_monorail01_2008-02-25.jpg/1024px-Seattle_monorail01_2008-02-25.jpg"
       }
     ],
    "buttons": [
      {
         "type": "openUrl",
         "title": "Official website",
         "value": "https://www.seattlemonorail.com"
       },
      {
        "type": "openUrl",
        "title": "Wikipedia page",
        "value": "https://en.wikipedia.org/wiki/Seattle_Center_Monorail"
       }
     ]
   }
}

```

### Teams SDK resources:

* [TypeScript hero card type](https://github.com/microsoft/teams.ts/blob/main/packages/api/src/models/card/hero-card.ts)
* [C# attachment model and card content types](https://github.com/microsoft/teams.net/blob/main/src/Microsoft.Teams.Apps/Schema/TeamsAttachment.cs)
* [Python hero card model](https://github.com/microsoft/teams.py/blob/main/packages/api/src/microsoft_teams/api/models/card/hero_card.py)

Use the hero card content type, `application/vnd.microsoft.card.hero`, when you create the attachment.

## List card

The list card provides a scrolling list of items.

| Features | Support |
| -------- | ------- |
| Bots in Teams | Supported |
| Message extensions | Not supported |
| Connectors | Not Supported |

### Properties of a list card

The following table provides the properties of a list card:

| Property | Type | Description |
| --- | --- | --- |
| title | Rich text | Title of the card. Maximum two lines. |
| items | Array of list items | Set of items applicable to the card. |
| buttons | Array of action objects | Set of actions applicable to the current card. Maximum 6. |

### Example of a list card

The following code shows an example of a list card:

```json
{
  "contentType": "application/vnd.microsoft.teams.card.list",
  "content": {
    "title": "Card title",
    "items": [
      {
        "type": "file",
        "id": "https://contoso.sharepoint.com/teams/new/Shared%20Documents/Report.xlsx",
        "title": "Report",
        "subtitle": "teams > new > design",
        "tap": {
          "type": "imBack",
          "value": "editOnline https://contoso.sharepoint.com/teams/new/Shared%20Documents/Report.xlsx"
        }
      },
      {
        "type": "resultItem",
        "icon": "https://cdn2.iconfinder.com/data/icons/social-icons-33/128/Trello-128.png",
        "title": "Trello title",
        "subtitle": "A Trello subtitle",
        "tap": {
          "type": "openUrl",
          "value": "http://trello.com"
        }
      },
      {
        "type": "section",
        "title": "Manager"
      },
      {
        "type": "person",
        "id": "JohnDoe@contoso.com",
        "title": "John Doe",
        "subtitle": "Manager",
        "tap": {
          "type": "imBack",
          "value": "whois JohnDoe@contoso.com"
        }
      }
    ],
    "buttons": [
      {
        "type": "imBack",
        "title": "Select",
        "value": "whois"
      }
    ]
  }
}
```

> [!NOTE]
> Connector card for Microsoft 365 Groups (retired)
>
>Office 365 Connectors in Teams, including connector-based incoming webhooks, were [retired in May 2026](https://devblogs.microsoft.com/microsoft365dev/retirement-of-office-365-connectors-within-microsoft-teams/) and no longer work. To post cards to a channel or chat from an external service, use a Workflows webhook in Power Automate. For setup steps, see [[Create incoming webhooks using Workflows](../../webhooks-and-connectors/how-to/add-incoming-webhook.md)].
>
>When you post through a Workflows webhook:
>
> * Adaptive Card and MessageCard payloads are both accepted.
> * MessageCard payloads display their content, but buttons and other interactive elements don't work. For an interactive card, use an Adaptive Card.
> * Messages appear under the Workflows bot's name and icon. You can't set a custom name or icon.

## Receipt card

Teams supports receipt cards, which enable bots to provide receipts to users. It typically contains the list of items to include on the receipt, such as tax and total information.

| **Features** | **Support** |
| -------- | ------- |
| Bots in Teams | Supported |
| Message extensions | Supported |
| Connectors | Not Supported |

### Example of a receipt card

:::image type="content" source="../../assets/images/Cards/receipt.png" alt-text="Screenshot shows an example of a receipt card.":::

The following code shows an example of a receipt card:

```json
{
  "contentType": "application/vnd.microsoft.card.receipt",
  "content": {
    "title": "John Doe",
    "facts": [
      {
        "key": "Order Number",
        "value": "1234"
      },
      {
        "key": "Payment Method",
        "value": "VISA 5555-****"
      }
    ],
    "items": [
      {
        "title": "Data Transfer",
        "image": {
          "url": "https://github.com/amido/azure-vector-icons/raw/master/renders/traffic-manager.png"
        },
        "price": "$ 38.45",
        "quantity": "368"
      },
      {
        "title": "App Service",
        "image": {
          "url": "https://github.com/amido/azure-vector-icons/raw/master/renders/cloud-service.png"
        },
        "price": "$ 45.00",
        "quantity": "720"
      }
    ],
    "total": "$ 90.95",
    "tax": "$ 7.50",
    "buttons": [
      {
        "type": "openUrl",
        "title": "More information",
        "image": "https://account.windowsazure.com/content/6.10.1.38-.8225.160809-1618/aux-pre/images/offer-icon-freetrial.png",
        "value": "https://azure.microsoft.com/en-us/pricing/"
      }
    ]
  }
}
```

The JSON example shows the receipt card attachment format. Use `application/vnd.microsoft.card.receipt` as the content type and the receipt object as the attachment content.

> [!NOTE]
> The Teams SDK APIs linked in this article don't provide a typed receipt card helper. Use a generic attachment for the receipt payload rather than assuming that a typed helper is available.

## Sign in card

The sign-in card in Teams prompts the user to sign in. It supports the `signin` and `openUrl` actions.

The sign in action can be used from any card in Teams, not just the sign in card. For more information, see [Add authentication to your Teams bot](~/bots/how-to/authentication/add-authentication.md).

| **Features** | **Support** |
| -------- | ------- |
| Bots in Teams | Supported |
| Message extensions | Not supported |
| Connectors | Not Supported |

### Teams SDK resources:

* [TypeScript sign in card type](https://github.com/microsoft/teams.ts/blob/main/packages/api/src/models/sign-in/sign-in-card.ts)
* [C# attachment model](https://github.com/microsoft/teams.net/blob/main/src/Microsoft.Teams.Apps/Schema/TeamsAttachment.cs)
* [Python sign-in card model](https://github.com/microsoft/teams.py/blob/main/packages/api/src/microsoft_teams/api/models/sign_in/card.py)

Use `application/vnd.microsoft.card.signin` as the attachment content type. A sign in card isn't an OAuth card, which uses `application/vnd.microsoft.card.oauth`.

## Thumbnail card

A thumbnail card typically contains a single thumbnail image, one or more buttons, and text.

| **Features** | **Support** |
| -------- | ------- |
| Bots in Teams | Supported |
| Message extensions | Supported |
| Connectors | Not Supported |

:::image type="content" source="../../assets/images/Cards/thumbnail.png" alt-text="Screenshot shows an example of a thumbnail card.":::

### Properties of a thumbnail card

The following table provides the properties of a thumbnail card:

| Property | Type | Description |
| --- | --- | --- |
| title | Rich text | Title of the card. Maximum two lines. |
| subtitle | Rich text | Subtitle of the card. Maximum two lines. |
| text | Rich text | Text appears under the subtitle. For formatting options, see [card formatting](~/task-modules-and-cards/cards/cards-format.md). |
| images | Array of images | Image displayed at the top of the card. Aspect ratio 1:1 square. |
| buttons | Array of action objects | Set of actions applicable to the current card. Maximum 6. |
| tap | Action object | Activated when the user taps on the card itself. |

### Example of a thumbnail card

The following code shows an example of a thumbnail card:

```json
{
  "contentType": "application/vnd.microsoft.card.thumbnail",
  "content": {
    "title": "Bender",
    "subtitle": "tale of a robot who dared to love",
    "text": "Bender Bending Rodríguez is a main character in the animated television series Futurama. He was created by series creators Matt Groening and David X. Cohen, and is voiced by John DiMaggio",
    "images": [
      {
        "url": "https://upload.wikimedia.org/wikipedia/en/a/a6/Bender_Rodriguez.png",
        "alt": "Bender Rodríguez"
      }
    ],
    "buttons": [
      {
        "type": "imBack",
        "title": "Thumbs Up",
        "image": "http://moopz.com/assets_c/2012/06/emoji-thumbs-up-150-thumb-autox125-140616.jpg",
        "value": "I like it"
      },
      {
        "type": "imBack",
        "title": "Thumbs Down",
        "image": "http://yourfaceisstupid.com/wp-content/uploads/2014/08/thumbs-down.png",
        "value": "I don't like it"
      },
      {
        "type": "openUrl",
        "title": "I feel lucky",
        "image": "http://thumb9.shutterstock.com/photos/thumb_large/683806/148441982.jpg",
        "value": "https://www.bing.com/images/search?q=bender&qpvt=bender&qpvt=bender&qpvt=bender&FORM=IGRE"
      }
    ],
    "tap": {
      "type": "imBack",
      "value": "Tapped it!"
    }
  }
}
```

### Teams SDK resources:

* [TypeScript thumbnail card type](https://github.com/microsoft/teams.ts/blob/main/packages/api/src/models/card/thumbnail-card.ts)
* [C# attachment model and card content types](https://github.com/microsoft/teams.net/blob/main/src/Microsoft.Teams.Apps/Schema/TeamsAttachment.cs)
* [Python thumbnail card model](https://github.com/microsoft/teams.py/blob/main/packages/api/src/microsoft_teams/api/models/card/thumbnail_card.py)

Use the thumbnail card content type, `application/vnd.microsoft.card.thumbnail`, when you create the attachment.

## Card collections

Card collections contain multiple Adaptive, hero, or thumbnail card attachments in one message. Set the message's `attachmentLayout` property to `carousel` for a horizontal carousel or `list` for a vertically stacked list.

An attachment collection is different from the Adaptive Card [`Carousel` element](https://adaptivecards.microsoft.com/?topic=Carousel), which contains pages inside a single Adaptive Card. The attachment layout APIs and collection limits in this section don't configure or define the limits of that element. Check host support before using the element.

### Carousel collection

The carousel layout shows a carousel of cards, optionally with associated action buttons. For Teams SDK layout APIs, see [Syntax for carousel collections](#syntax-for-carousel-collections).

| **Features** | **Support** |
| -------- | ------- |
| Bots in Teams | Supported |
| Message extensions | Not supported |
| Connectors | Not Supported |

> [!NOTE]
> A carousel can display a maximum of ten cards per message.

#### Properties of a carousel card

Properties of a carousel card are the same as those of hero and thumbnail cards.

#### Example of a carousel collection

:::image type="content" source="../../assets/images/Cards/carousel.png" alt-text="Screenshot shows an example of a carousel collection.":::

The following code shows an example of a carousel collection. Cards that use `height: "stretch"` declare schema version 1.1 or later, because the element `height` property was introduced in version 1.1.

```json
{
 "attachmentLayout": "carousel",
 "attachments":[
    {
      "contentType": "application/vnd.microsoft.card.adaptive",
      "content": {
        "type": "AdaptiveCard",
        "version": "1.1",
        "body": [
          {
            "type": "Container",
            "items": [
              {
                "type": "TextBlock",
                "size": "extraLarge",
                "weight": "bolder",
                "text": "Welcome to Employee Connect",
                "height": "stretch"
              },
              {
                "type": "TextBlock",
                "size": "medium",
                "weight": "bolder",
                "text": "Add events to your calendar",
                "height": "stretch"
              },
              {
                "type": "TextBlock",
                "weight": "bolder",
                "text": "The bot can send \r\rnotification to remind \r\ryou about the latest \r\revents and trainings.",
                "wrap": true,
                "height": "stretch"
              },
              {
                "type": "ColumnSet",
                "columns": [
                  {
                    "type": "Column",
                    "items": [],
                    "height": "stretch"
                  }
                ]
              },
              {
                "type": "ColumnSet",
                "columns": [
                  {
                    "type": "Column",
                    "items": [],
                    "height": "stretch"
                  }
                ]
              }
            ]
          }
        ],
        "actions": [
          {
            "type": "Action.Submit",
            "title": "Let's get started"
          }
        ]
      }
    },
    {
      "contentType": "application/vnd.microsoft.card.adaptive",
      "content": {
        "type": "AdaptiveCard",
        "version": "1.2",
        "body": [
          {
            "type": "Container",
            "items": [
              {
                "type": "TextBlock",
                "size": "large",
                "weight": "bolder",
                "text": "Employee connect"
              },
              {
                "type": "TextBlock",
                "text": "The bot can send notifications \r\rto remind you about the latest \r\r events and trainings",
                "wrap": true,
              },
              {
                "type": "ColumnSet",
                "columns": [
                  {
                    "type": "Column",
                    "items": [],
                    "height": "stretch"
                  }
                ]
              },
              {
                "type": "ColumnSet",
                "columns": [
                  {
                    "type": "Column",
                    "items": [],
                    "height": "stretch"
                  }
                ]
              }
            ]
          }
        ],
        "actions": [
          {
            "type": "Action.Submit",
            "title": "Let's get started"
          }
        ]
      }
    },
    {
      "contentType": "application/vnd.microsoft.card.adaptive",
      "content": {
        "type": "AdaptiveCard",
        "version": "1.1",
        "body": [
          {
            "type": "Container",
            "items": [
              {
                "type": "TextBlock",
                "size": "large",
                "weight": "bolder",
                "text": "Employee Connect final"
              },
              {
                "type": "TextBlock",
                "weight": "bolder",
                "text": "Create and manage your tasks",
                "wrap": true
              },
              {
                "type": "TextBlock",
                "text": "The app identifies all your pending tasks \r\r and helps you manage everything at \r\r one place.",
                "wrap": true
              },
              {
                "type": "TextBlock",
                "weight": "bolder",
                "text": "Try these commands \r\r- Pending Submissions \r\r- Pending Approvals- My Tools",
                "wrap": true,
                "height": "stretch"
              }
            ]
          }
        ],
        "actions": [
          {
            "type": "Action.Submit",
            "title": "Let's get started"
          }
        ]
      }
    }
  ]
}
```

#### Syntax for carousel collections

Set `attachmentLayout` to `carousel` on the message that contains the card attachments. In Teams SDK, use the TypeScript [`withAttachmentLayout`](https://github.com/microsoft/teams.ts/blob/main/packages/api/src/activities/message/message.ts) method with the value `carousel`, or the C# [`WithAttachmentLayout`](https://github.com/microsoft/teams.net/blob/main/src/Microsoft.Teams.Apps/MessageActivityInput.cs) method with `AttachmentLayoutType.Carousel`.

In Python Teams SDK, use `MessageActivityInput.with_attachment_layout("carousel")`. The [`with_attachment_layout`](https://github.com/microsoft/teams.py/blob/main/packages/api/src/microsoft_teams/api/activities/message/message.py) method sets the model's `attachment_layout` field, which corresponds to `attachmentLayout` in the message payload.

### List collection

The list layout shows a vertically stacked list of cards, optionally with associated action buttons.

| **Features** | **Support** |
| -------- | ------- |
| Bots in Teams | Supported |
| Message extensions | Supported |
| Connectors | Not Supported |

#### Example of a list collection

:::image type="content" source="../../assets/images/Cards/list.png" alt-text="Screenshot shows an example of a list collection.":::

Properties of list collections are the same as those of hero and thumbnail cards.

A list can display a maximum of 10 cards per message.

> [!NOTE]
> Some combinations of list cards aren't yet supported on iOS and Android.

#### Syntax for list collections

Set `attachmentLayout` to `list` on the message that contains the card attachments. In Teams SDK, use the TypeScript [`withAttachmentLayout`](https://github.com/microsoft/teams.ts/blob/main/packages/api/src/activities/message/message.ts) method with the value `list`, or the C# [`WithAttachmentLayout`](https://github.com/microsoft/teams.net/blob/main/src/Microsoft.Teams.Apps/MessageActivityInput.cs) method with `AttachmentLayoutType.List`.

In Python Teams SDK, use the [`MessageActivityInput.with_attachment_layout`](https://github.com/microsoft/teams.py/blob/main/packages/api/src/microsoft_teams/api/activities/message/message.py) method with the value `"list"`. This sets the model's `attachment_layout` field, which corresponds to `attachmentLayout` in the message payload.

## Cards not supported in Teams

* Animation cards
* Audio cards
* Video cards

## Code samples

| Sample name | Description | TypeScript | C# | Python |
| --- | --- | --- | --- | --- |
| Bot Cards | Demonstrates Adaptive Card actions and visibility toggling with Teams SDK. | [View](https://github.com/OfficeDev/Microsoft-Teams-Samples/tree/main/samples/TeamsSDK/bot-cards/nodejs/bot-cards) | [View](https://github.com/OfficeDev/Microsoft-Teams-Samples/tree/main/samples/TeamsSDK/bot-cards/dotnet/bot-cards) | [View](https://github.com/OfficeDev/Microsoft-Teams-Samples/tree/main/samples/TeamsSDK/bot-cards/python/bot-cards) |

This sample focuses on Adaptive Cards. It doesn't demonstrate all the card types listed in this article. Follow the language-specific sample instructions to configure and install the app.

## See also

* [Cards and dialogs](../cards-and-task-modules.md)
* [Building Adaptive Cards](build-with-teams-sdk.md)
* [Executing Actions](executing-actions.md)
* [Up-to-date cards](~/task-modules-and-cards/cards/universal-actions-for-adaptive-cards/up-to-date-views.md)
* [Work with Universal Actions for Adaptive Cards](~/task-modules-and-cards/cards/universal-actions-for-adaptive-cards/work-with-universal-actions-for-adaptive-cards.md)
* [Adaptive Cards overflow menu](~/task-modules-and-cards/cards/cards-format.md#adaptive-cards-overflow-menu)
* [Create connectors for Microsoft 365 Groups](../../webhooks-and-connectors/how-to/connectors-creating.md)
