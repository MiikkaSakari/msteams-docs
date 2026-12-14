---
title: Use dialogs in Microsoft Teams bots
description: Learn how to use dialogs with Microsoft Teams bots using the Teams SDK, invoke and submit dialogs with Adaptive Cards, and respond to dialog events.
ms.localizationpriority: medium
ms.topic: how-to
ms.date: 12/11/2026
---

# Use dialogs with bots

Invoke dialogs (referred as task modules in TeamsJS v1.x) from Microsoft Teams bots using `Action.Submit` buttons on Adaptive Cards with `data.msteams.type` set to `task/fetch`. Dialogs provide a focused interaction by opening a pop-up window for the user, making them ideal for complex forms or multi-step workflows.

There are two ways of invoking dialogs:

* An invoke message `task/fetch`: Use an Adaptive Card button that triggers `task/fetch` to fetch either an HTML or Adaptive Card-based dialog dynamically from your bot. In TypeScript, use `SubmitAction` with `TaskFetchSubmitActionData` as its `data.msteams` value.
* Deep link URLs: Using the [deep link syntax for dialogs](../../concepts/build-and-test/deep-link-application.md#deep-link-to-open-a-dialog), you can use the [`Action.OpenUrl`](~/task-modules-and-cards/cards/cards-actions.md#actionopenurl) card action for Adaptive Cards. With deep link URLs, the dialog URL or Adaptive Card body is already known to avoid a server round-trip relative to `task/fetch`.

> [!IMPORTANT]
> Each `url` and `fallbackUrl` must implement the HTTPS encryption protocol.

> [!NOTE]
> In Teams client v1, dialogs were called task modules. They may occasionally be used synonymously.

## Create a dialog launcher

To invoke a dialog from a bot, send an Adaptive Card with `Action.Submit` buttons whose `data.msteams.type` is `task/fetch`. Each button includes data that your bot uses to determine which dialog content to return.

[!INCLUDE [ocdi-warning](../../includes/tabs/ocdi-warning.md)]

:::image type="content" source="../../assets/images/task-module/task-module-invoke-request-response.png" alt-text="task/fetch request or response":::

The following steps provide instructions on how to invoke a dialog (referred as task module in TeamsJS v1.x) using `task/fetch`:

1. Send an Adaptive Card with a **Buy** button that triggers `task/fetch`. In TypeScript, use `SubmitAction` with `TaskFetchSubmitActionData` as its `data.msteams` value. Include any data your bot needs to select the dialog content.
1. Handle the `task/fetch` invoke with `app.on('dialog.open', ...)` in TypeScript, `teams.OnTaskFetch(...)` in C# SDK v2.1, or `@app.on_dialog_open` in Python. For more information, see [Invoke and dismiss dialogs](invoking-task-modules.md).
1. Return a `continue` response whose `task.value` contains either `card` for an Adaptive Card dialog or `url` for a webpage dialog. For more information on response schemas, see [Handle dialog submit events](#handle-dialog-submit-events). The following example contains a [TaskInfo object](invoking-task-modules.md) embedded in a wrapper object:

    ```json
    {
      "task": {
        "type": "continue",
        "value": {
          "title": "Task module title",
          "height": 500,
          "width": "medium",
          "url": "https://contoso.com/msteams/taskmodules/newcustomer",
          "fallbackUrl": "https://contoso.com/msteams/taskmodules/newcustomer"
        }
      }
    }
    ```

    In the Microsoft Teams JavaScript client library (TeamsJS), use [dialog.url.bot.open()](/javascript/api/@microsoft/teams-js/dialog.url.bot) for webpage dialogs or [dialog.adaptiveCard.bot.open()](/javascript/api/@microsoft/teams-js/dialog.adaptivecard.bot) for Adaptive Card dialogs that submit results to a bot. These APIs open known dialog content rather than fetching it through `task/fetch`.

1. Microsoft Teams uses `task.value` from the response to display the dialog.

The next section provides details on submitting the result of a dialog.

## Submit the result of a dialog

When the user finishes with the dialog, the result is submitted back to your app. How submission works depends on the dialog content type:

* **Adaptive Card (TaskInfo.card)**: When the user selects an `Action.Submit` button, Teams sends a dialog submit event to your app. Your dialog submit handler receives the form data from the card. In C# SDK v2.1, use `teams.OnTaskSubmit(...)`. For earlier C# SDK versions, use the `[TaskSubmit]` attribute. In TypeScript, use `app.on('dialog.submit', ...)`. In Python, use `@app.on_dialog_submit`.
* **Webpage (TaskInfo.url)**: The webpage calls `microsoftTeams.dialog.url.submit(formData, appId)` from the TeamsJS client library, where `appId` identifies the app that opened the dialog. This triggers the same dialog submit event in your app.

## Handle dialog submit events

When the user submits a dialog, the bot receives a `task/submit` invoke message. You have several options when responding:

If the submission handler also responds with a separate chat message through the Teams SDK context, that message is placed relative to the card whose button opened the dialog. In a chat that supports threading, a message sent for a card inside a thread goes into that thread. For a top-level card, the send method stays at the top level, while a reply or the default stream starts a thread under the card when the card message can be a thread root (Teams SDK 2.3.0 and later). This routing applies to chat messages, not the dialog response types below. See [How context-level replies are placed](../../bots/how-to/conversations/agent-chat-threads.md#how-context-level-replies-are-placed).

| Response type | Scenario |
|---|---|
| No response | The simplest response is no response at all. Your bot isn't required to respond when the user finishes with the dialog. |
| `MessageTask` | Teams displays a message in a pop-up message box in the dialog. |
| `ContinueTask` | Allows you to chain sequences of Adaptive Cards together in a wizard or multi-step experience. |

The following tabs show how to handle dialog submit events in .NET, TypeScript, and Python:

# [C# SDK v2.1](#tab/csharp)

```csharp
using System.Text.Json;
using Microsoft.Teams.Apps;
using Microsoft.Teams.Apps.TaskModules;

teams.OnTaskSubmit(async (context, cancellationToken) =>
{
  var data = context.Activity.Value?.Data as JsonElement?;
    if (data == null)
    {
    return TaskModuleResponse.CreateBuilder()
      .WithType(TaskModuleResponseTypes.Message)
      .WithMessage("No data found in the activity value")
      .Build();
    }

    var submissionType = data.Value.TryGetProperty("submissiondialogtype", out var submissionTypeObj) && submissionTypeObj.ValueKind == JsonValueKind.String
        ? submissionTypeObj.ToString()
        : null;

    string? GetFormValue(string key)
    {
        if (data.Value.TryGetProperty(key, out var val))
        {
            if (val is JsonElement element)
                return element.GetString();
            return val.ToString();
        }
        return null;
    }

    switch (submissionType)
    {
        case "simple_form":
            var name = GetFormValue("name") ?? "Unknown";
            await context.SendAsync($"Hi {name}, thanks for submitting the form!", cancellationToken);
            return TaskModuleResponse.CreateBuilder()
              .WithType(TaskModuleResponseTypes.Message)
              .WithMessage("Form was submitted")
              .Build();
        default:
            return TaskModuleResponse.CreateBuilder()
              .WithType(TaskModuleResponseTypes.Message)
              .WithMessage("Unknown submission type")
              .Build();
    }
      });
```

# [C# SDK<2.1(legacy)](#tab/csharp-legacy)

```csharp
using System.Text.Json;
using Microsoft.Teams.Api.TaskModules;
using Microsoft.Teams.Apps;
using Microsoft.Teams.Apps.Activities.Invokes;
using Microsoft.Teams.Apps.Annotations;
using Microsoft.Teams.Common.Logging;

[TaskSubmit]
public async Task<Microsoft.Teams.Api.TaskModules.Response> OnTaskSubmit([Context] Tasks.SubmitActivity activity, [Context] IContext.Client client, [Context] ILogger log)
{
    var data = activity.Value?.Data as JsonElement?;
    if (data == null)
    {
        log.Info("[TASK_SUBMIT] No data found in the activity value");
        return new Microsoft.Teams.Api.TaskModules.Response(
            new Microsoft.Teams.Api.TaskModules.MessageTask("No data found in the activity value"));
    }

    var submissionType = data.Value.TryGetProperty("submissiondialogtype", out var submissionTypeObj) && submissionTypeObj.ValueKind == JsonValueKind.String
        ? submissionTypeObj.ToString()
        : null;

    string? GetFormValue(string key)
    {
        if (data.Value.TryGetProperty(key, out var val))
        {
            if (val is JsonElement element)
                return element.GetString();
            return val.ToString();
        }
        return null;
    }

    switch (submissionType)
    {
        case "simple_form":
            var name = GetFormValue("name") ?? "Unknown";
            await client.Send($"Hi {name}, thanks for submitting the form!");
            return new Microsoft.Teams.Api.TaskModules.Response(
                new Microsoft.Teams.Api.TaskModules.MessageTask("Form was submitted"));
        default:
            return new Microsoft.Teams.Api.TaskModules.Response(
                new Microsoft.Teams.Api.TaskModules.MessageTask("Unknown submission type"));
    }
}
```

# [TypeScript](#tab/nodejs)

```typescript
import { App } from '@microsoft/teams.apps';
// ...

app.on('dialog.submit', async ({ activity, send, next }) => {
  const dialogType = activity.value.data?.submissiondialogtype;

  if (dialogType === 'simple_form') {
    const name = activity.value.data.name;
    await send(`Hi ${name}, thanks for submitting the form!`);
    return {
      task: {
        type: 'message',
        value: 'Form was submitted',
      },
    };
  }

  if (dialogType === 'webpage_dialog') {
    const name = activity.value.data.name;
    const email = activity.value.data.email;
    await send(`Hi ${name}, thanks for submitting the form! We got that your email is ${email}`);
    return {
      status: 200,
    };
  }
});
```

# [Python](#tab/python)

```python
from typing import Optional, Any
from microsoft_teams.api import TaskSubmitInvokeActivity, InvokeResponse, TaskModuleResponse, TaskModuleMessageResponse
from microsoft_teams.apps import ActivityContext

@app.on_dialog_submit
async def handle_dialog_submit(ctx: ActivityContext[TaskSubmitInvokeActivity]):
    data: Optional[Any] = ctx.activity.value.data
    dialog_type = data.get("submissiondialogtype") if data else None

    if dialog_type == "webpage_dialog":
        name = data.get("name") if data else None
        email = data.get("email") if data else None
        await ctx.send(f"Hi {name}, thanks for submitting the form! We got that your email is {email}")
        return InvokeResponse(
            body=TaskModuleResponse(task=TaskModuleMessageResponse(value="Form submitted successfully"))
        )
```

---

## Multi-step dialog chaining

You can chain Adaptive Cards into a multi-step wizard by returning a `ContinueTask` response from the submit handler. Each step returns a new card, and the final step returns a `MessageTask` to close the dialog.

# [C# SDK v2.1](#tab/csharp)

```csharp
using System.Text.Json;
using Microsoft.Teams.Apps;
using Microsoft.Teams.Apps.Schema;
using Microsoft.Teams.Apps.TaskModules;
using Microsoft.Teams.Cards;

// Add these cases to your OnTaskSubmit method
case "webpage_dialog_step_1":
    var nameStep1 = GetFormValue("name") ?? "Unknown";
    var nextStepCardJson = $$"""
    {
        "type": "AdaptiveCard",
        "version": "1.4",
        "body": [
            {
                "type": "TextBlock",
                "text": "Email",
                "size": "Large",
                "weight": "Bolder"
            },
            {
                "type": "Input.Text",
                "id": "email",
                "label": "Email",
                "placeholder": "Enter your email",
                "isRequired": true
            }
        ],
        "actions": [
            {
                "type": "Action.Submit",
                "title": "Submit",
                "data": {"submissiondialogtype": "webpage_dialog_step_2", "name": "{{nameStep1}}"}
            }
        ]
    }
    """;

    var nextStepCard = JsonSerializer.Deserialize<AdaptiveCard>(nextStepCardJson)
        ?? throw new InvalidOperationException("Failed to deserialize next step card");

    TeamsAttachment nextStepAttachment = TeamsAttachment.CreateBuilder()
      .WithAdaptiveCard(JsonSerializer.SerializeToElement(nextStepCard))
      .Build();

    return TaskModuleResponse.CreateBuilder()
      .WithType(TaskModuleResponseTypes.Continue)
      .WithTitle($"Thanks {nameStep1} - Get Email")
      .WithCard(nextStepAttachment)
      .Build();

case "webpage_dialog_step_2":
    var nameStep2 = GetFormValue("name") ?? "Unknown";
    var emailStep2 = GetFormValue("email") ?? "No email";
    await context.SendAsync($"Hi {nameStep2}, thanks for submitting the form! We got that your email is {emailStep2}", cancellationToken);
    return TaskModuleResponse.CreateBuilder()
      .WithType(TaskModuleResponseTypes.Message)
      .WithMessage("Multi-step form completed successfully")
      .Build();
```

# [C# SDK<2.1(legacy)](#tab/csharp-legacy)

```csharp
using System.Text.Json;
using Microsoft.Teams.Api;
using Microsoft.Teams.Api.TaskModules;
using Microsoft.Teams.Cards;

// Add these cases to your OnTaskSubmit method
case "webpage_dialog_step_1":
    var nameStep1 = GetFormValue("name") ?? "Unknown";
    var nextStepCardJson = $$"""
    {
        "type": "AdaptiveCard",
        "version": "1.4",
        "body": [
            {
                "type": "TextBlock",
                "text": "Email",
                "size": "Large",
                "weight": "Bolder"
            },
            {
                "type": "Input.Text",
                "id": "email",
                "label": "Email",
                "placeholder": "Enter your email",
                "isRequired": true
            }
        ],
        "actions": [
            {
                "type": "Action.Submit",
                "title": "Submit",
                "data": {"submissiondialogtype": "webpage_dialog_step_2", "name": "{{nameStep1}}"}
            }
        ]
    }
    """;

    var nextStepCard = JsonSerializer.Deserialize<AdaptiveCard>(nextStepCardJson)
        ?? throw new InvalidOperationException("Failed to deserialize next step card");

    var nextStepTaskInfo = new TaskInfo
    {
        Title = $"Thanks {nameStep1} - Get Email",
        Card = new Attachment
        {
            ContentType = new ContentType("application/vnd.microsoft.card.adaptive"),
            Content = nextStepCard
        }
    };

    return new Response(new ContinueTask(nextStepTaskInfo));

case "webpage_dialog_step_2":
    var nameStep2 = GetFormValue("name") ?? "Unknown";
    var emailStep2 = GetFormValue("email") ?? "No email";
    await client.Send($"Hi {nameStep2}, thanks for submitting the form! We got that your email is {emailStep2}");
    return new Response(new MessageTask("Multi-step form completed successfully"));
```

# [TypeScript](#tab/nodejs)

```typescript
import { cardAttachment } from '@microsoft/teams.api';
import { AdaptiveCard, TextInput, SubmitAction } from '@microsoft/teams.cards';

// Return from dialog.submit handler to chain to the next step
const dialogCard = new AdaptiveCard(
  {
    type: 'TextBlock',
    text: 'This is a multi-step form',
    size: 'Large',
    weight: 'Bolder',
  },
  new TextInput()
    .withLabel('Name')
    .withIsRequired()
    .withId('name')
    .withPlaceholder('Enter your name')
)
  .withActions(
    new SubmitAction()
      .withTitle('Submit')
      .withData({ submissiondialogtype: 'webpage_dialog_step_1' })
  );

return {
  task: {
    type: 'continue',
    value: {
      title: 'Multi-step Form Dialog',
      card: cardAttachment('adaptive', dialogCard),
    },
  },
};
```

# [Python](#tab/python)

```python
# In your on_dialog_submit handler, return a ContinueTask to show the next step
from microsoft_teams.api import TaskModuleResponse, TaskModuleContinueResponse, CardTaskModuleTaskInfo
from microsoft_teams.cards import AdaptiveCard, TextInput, SubmitAction, Attachment

next_card = AdaptiveCard(
    body=[
        {"type": "TextBlock", "text": "Step 2: Enter Email", "size": "Large", "weight": "Bolder"},
        {"type": "Input.Text", "id": "email", "label": "Email", "placeholder": "Enter your email", "isRequired": True}
    ],
    actions=[
        {"type": "Action.Submit", "title": "Submit", "data": {"submissiondialogtype": "webpage_dialog_step_2", "name": name}}
    ]
)

return InvokeResponse(
    body=TaskModuleResponse(
        task=TaskModuleContinueResponse(
            value=CardTaskModuleTaskInfo(
                title=f"Thanks {name} - Get Email",
                card=Attachment(content_type="application/vnd.microsoft.card.adaptive", content=next_card)
            )
        )
    )
)
```

---

<a name="bot-framework-card-actions-vs-adaptive-card-actionsubmit-actions"></a>

### Open a dialog with Adaptive Card Action.Submit

Set `data.msteams.type` to `task/fetch` in an Adaptive Card `Action.Submit` button to tell Teams to send a `task/fetch` invoke to your bot. Keep any custom data alongside the `msteams` object.

In TypeScript, use `SubmitAction` with [TaskFetchSubmitActionData](/javascript/api/teams-sdk-typescript/@microsoft/teams.cards/taskfetchsubmitactiondata) as its `data.msteams` value. `TaskFetchSubmitActionData` sets the Teams-specific `type` to `task/fetch` and replaces the deprecated `TaskFetchAction`.

The following JSON shows the `Action.Submit` button:

```json
{
  "type": "Action.Submit",
  "id": "btnBuy",
  "title": "Buy",
  "data": {
    "msteams": {
      "type": "task/fetch"
    }
  }
}
```

Handle the invoke with `app.on('dialog.open', ...)` in TypeScript, `teams.OnTaskFetch(...)` in C# (Teams SDK v2.1), or `@app.on_dialog_open` in Python. Return a `continue` response containing the dialog content, as described in [Create a dialog launcher](#create-a-dialog-launcher).

## Code sample

|Sample name | Description | .NET | Node.js | Python |
|----------------|-----------------|--------------|----------------|----------------|
| Bot dialogs with Teams SDK | This sample demonstrates how to use Teams SDK to open Adaptive Card and webpage dialogs, handle form submissions, and create multi-step dialogs in Microsoft Teams. |[View](https://github.com/OfficeDev/Microsoft-Teams-Samples/tree/main/samples/TeamsSDK/bot-task-modules/dotnet/bot-task-modules)|[View](https://github.com/OfficeDev/Microsoft-Teams-Samples/tree/main/samples/TeamsSDK/bot-task-modules/nodejs/bot-task-modules)| [View](https://github.com/OfficeDev/Microsoft-Teams-Samples/tree/main/samples/TeamsSDK/bot-task-modules/python/bot-task-modules) |

## See also

* [Cards and dialogs](../cards-and-task-modules.md)
* [Teams SDK Dialogs overview](/microsoftteams/platform/teams-sdk/in-depth-guides/dialogs/overview)
* [Teams SDK Adaptive Cards - Executing Actions](/microsoftteams/platform/teams-sdk/in-depth-guides/adaptive-cards/executing-actions)
* [Migrate from BotBuilder to Teams SDK](/microsoftteams/platform/teams-sdk/migrations/botbuilder/overview)
