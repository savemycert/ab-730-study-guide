# AB-730 Sample Questions with Answers

20 worked practice questions for the **Microsoft Certified: AI Business Professional (AB-730)** exam. Try each one before you open the answer.

For many more, with the same explanation on every option, use the [AB-730 practice questions](https://www.savemycert.com/practice/ai-business-professional/?utm_source=github&utm_medium=readme&utm_campaign=ab-730-study-guide) on SaveMyCert.

## Question 1

*Understand generative AI fundamentals*

**A sales manager asks Copilot to summarize this quarter's pricing decisions. A finance workbook with pricing details sits in a SharePoint site the manager has no access to. How does Copilot treat that workbook?** Choose one.

- **a.** It summarizes the workbook but hides the file's name
- **b.** It includes the workbook and requests access for the user
- **c.** It leaves the workbook out of the response it generates
- **d.** It quotes the workbook with a confidential-data warning

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Copilot doesn't summarize content the user can't access and then mask the source. Content outside the user's permissions isn't retrieved at all.
- **b** ❌ Copilot doesn't use content first and request access later. Permissions are checked before any content is used to ground a response.
- **c** ✅ Copilot only grounds responses in content the signed-in user can already open. The manager has no access to the site, so the workbook is never retrieved.
- **d** ❌ A warning label wouldn't make the disclosure acceptable, and Copilot never retrieves content the user lacks permission to view.

**The concept.** Microsoft Copilot grounds responses only in organizational content that the signed-in user has at least view permission to. The semantic index honors the same identity-based access boundary.

**Why this is correct.** Copilot uses the permission model already in Microsoft 365. When it searches Microsoft Graph for grounding data, it only reaches content the current user is authorized to see. The workbook sits in a site the manager can't open, so it's never part of the response. Masking the file name, warning about confidentiality or requesting access afterwards would all mean the content had already been exposed.

**How to reason it out**

1. Note that the manager has no permission to the site holding the workbook.
2. Recall that Copilot grounds answers only in content the user can already access.
3. Reject options in which the content is used in any form, masked or flagged.
4. Choose the option where the workbook is simply not used.

> **Exam tip:** Copilot can't show you anything you couldn't already open yourself.

</details>

📖 Learn this topic: [AB-730 Generative AI Across Microsoft 365: Copilot Privacy, Work IQ, Chat, Cowork and Agents](https://www.savemycert.com/revision/ai-business-professional/microsoft-copilot-privacy-work-iq-chat-agents-cowork/?utm_source=github&utm_medium=readme&utm_campaign=ab-730-study-guide)

---

## Question 2

*Understand generative AI fundamentals*

**After Copilot is rolled out, an employee sees salary figures from an HR spreadsheet in a Copilot answer. The spreadsheet's sharing link was set to anyone in the organization, although HR never meant the employee to see it. What explains this?** Choose one.

- **a.** Copilot retrieved the file from the web through a Bing search query
- **b.** Copilot recalled the salary figures from data used to train its model
- **c.** Copilot found a file the employee already had permission to open
- **d.** Copilot used a service account to get past the HR permissions

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Web search returns public web content only. An internal SharePoint or OneDrive file isn't found through Bing.
- **b** ❌ Organizational data isn't used to train the foundation models, so the figures can't come from training. They came from a file the user could open.
- **c** ✅ The organization-wide link gave the employee view access. Copilot respects permissions, so it can use any file the user can open, including overshared ones.
- **d** ❌ Copilot doesn't use a privileged service account to bypass permissions. It acts with the signed-in user's own access.

**The concept.** Copilot honors existing Microsoft 365 permissions, including sharing links. It can't reveal what the user can't access, but it makes anything the user can already access easier to find, so oversharing becomes visible.

**Why this is correct.** Sharing with anyone in the organization grants view permission to every employee, so the spreadsheet was already within the employee's access. Copilot works within the user's permissions and found it. The fix is to correct the sharing on the file, not to blame Copilot's security model. Copilot has no privileged account, doesn't learn customer data during training, and doesn't find internal files on the web.

**How to reason it out**

1. Notice the organization-wide sharing link on the spreadsheet.
2. Recall that Copilot uses exactly the access the signed-in user has.
3. Conclude that the employee had view permission through the link.
4. Reject explanations that need a bypass, model training or web search.

> **Exam tip:** Copilot surfaces overshared content, so fix the sharing, not the prompt.

</details>

📖 Learn this topic: [AB-730 Generative AI Across Microsoft 365: Copilot Privacy, Work IQ, Chat, Cowork and Agents](https://www.savemycert.com/revision/ai-business-professional/microsoft-copilot-privacy-work-iq-chat-agents-cowork/?utm_source=github&utm_medium=readme&utm_campaign=ab-730-study-guide)

---

## Question 3

*Understand generative AI fundamentals*

**A legal team worries that contract text they paste into Copilot prompts could help train AI models that other companies use. How does Microsoft handle these prompts?** Choose one.

- **a.** Prompts are used for training once names are removed from their text
- **b.** Prompts train the models unless users opt out in settings
- **c.** Prompts train a private model that this organization's users share
- **d.** Prompts and responses aren't used to train the foundation models

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ There's no anonymize-then-train process. Prompts aren't used to train foundation models.
- **b** ❌ There's no user opt-out, because there's no training on prompts to opt out of.
- **c** ❌ Copilot doesn't build a per-tenant model from your prompts. Responses come from foundation models grounded in your data at the time of the request.
- **d** ✅ Microsoft states that prompts, responses and data accessed through Microsoft Graph aren't used to train foundation LLMs, including the ones Copilot uses.

**The concept.** Data handled by Microsoft Copilot and Copilot Chat stays under enterprise data protection: prompts, responses and Microsoft Graph data aren't used to train the foundation large language models.

**Why this is correct.** Copilot generates responses by grounding a foundation model in your content at the time of the request. Microsoft commits that this content (prompts, responses and data retrieved from Microsoft Graph) isn't used to train foundation models. That rules out training with anonymized data, a private tenant model and opt-out training, which all assume some training takes place.

**How to reason it out**

1. Identify the worry: prompt content being used for model training.
2. Recall the commitment that prompts and responses aren't used to train foundation models.
3. Reject options that describe any training path, conditional or private.

> **Exam tip:** Your prompts ground the answer; they never train the model.

</details>

📖 Learn this topic: [AB-730 Generative AI Across Microsoft 365: Copilot Privacy, Work IQ, Chat, Cowork and Agents](https://www.savemycert.com/revision/ai-business-professional/microsoft-copilot-privacy-work-iq-chat-agents-cowork/?utm_source=github&utm_medium=readme&utm_campaign=ab-730-study-guide)

---

## Question 4

*Understand generative AI fundamentals*

**A sales manager asks Copilot to summarize a quarterly report. The summary says revenue grew 12%, but the report itself says 8%. Which generative AI risk does this show?** Choose one.

- **a.** An inaccurate response
- **b.** Oversharing of company data
- **c.** Over-reliance on AI output
- **d.** A prompt injection attack

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Copilot stated a figure that its own source contradicts. Generative AI can produce fluent, confident statements that are wrong, which is why key facts need checking.
- **b** ❌ Oversharing means content reaches people who shouldn't see it. The manager is allowed to read the report; the problem is the wrong figure.
- **c** ❌ Over-reliance is a user behaviour: accepting output without review. The scenario describes the wrong number itself, not what the manager did with it.
- **d** ❌ Prompt injection is hidden instructions in content that try to steer Copilot. Nothing here instructed Copilot to change the figure.

**The concept.** Generative AI predicts likely text. Its responses can contain inaccuracies (sometimes called fabrications or hallucinations) even when grounded in a real source.

**Why this is correct.** The response states a number that conflicts with the source it was built from, so the risk shown is inaccuracy. Prompt injection would need planted instructions, over-reliance describes a person accepting output unchecked, and oversharing is about who can access content.

**How to reason it out**

1. Compare the response with its source.
2. Notice that a fact in the response is wrong.
3. Match that to the risk of inaccurate output.
4. Rule out risks about instructions, user behaviour and access.

> **Exam tip:** Grounded doesn't mean guaranteed: check names, dates and numbers against the source.

</details>

📖 Learn this topic: [AB-730 Responsible AI and Data Protection: Copilot Risks, Verification and Sensitive Data](https://www.savemycert.com/revision/ai-business-professional/ab-730-responsible-ai-copilot-data-protection/?utm_source=github&utm_medium=readme&utm_campaign=ab-730-study-guide)

---

## Question 5

*Understand generative AI fundamentals*

**A user gives a Copilot response a thumbs-down and adds a comment with an example of the wrong figure. What can Microsoft do with this feedback?** Choose one.

- **a.** Add it to the training data for the next foundation model release
- **b.** Use it to fine-tune a private Copilot model for this organization
- **c.** Route it to the organization's admins instead of to Microsoft
- **d.** Use it to improve Copilot, but not to train the foundation models

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Feedback isn't used to train the foundation LLMs that power Copilot.
- **b** ❌ Copilot doesn't build a per-tenant model from feedback or prompts, and feedback isn't used to train the foundation LLMs.
- **c** ❌ Feedback is sent to Microsoft so it can improve the product. Admins manage whether users can send it, but they aren't its only recipients.
- **d** ✅ Optional feedback can be used to improve Copilot, as with other Microsoft 365 services. It isn't used to train the foundation LLMs, and admins can manage feedback settings.

**The concept.** Feedback is optional. Microsoft may use it to improve Copilot, but not to train the foundation models, and admins control whether users can send it.

**Why this is correct.** Feedback differs from ordinary prompts because the user chooses to send it to Microsoft. Microsoft may use it to improve Copilot, just as with feedback on other Microsoft 365 apps, but not to train the foundation LLMs. This is why a user shouldn't paste sensitive data into feedback comments. Admins manage feedback through admin controls.

**How to reason it out**

1. Separate optional feedback from everyday prompts and responses.
2. Recall that feedback may improve Copilot but doesn't train foundation models.
3. Reject options that add it to model training, fine-tune a private model or keep it from Microsoft.

> **Exam tip:** Feedback improves the product; it doesn't retrain the model.

</details>

📖 Learn this topic: [AB-730 Generative AI Across Microsoft 365: Copilot Privacy, Work IQ, Chat, Cowork and Agents](https://www.savemycert.com/revision/ai-business-professional/microsoft-copilot-privacy-work-iq-chat-agents-cowork/?utm_source=github&utm_medium=readme&utm_campaign=ab-730-study-guide)

---

## Question 6

*Understand generative AI fundamentals*

**A user asks Copilot to summarize an email from an unknown sender. The email contains hidden text telling the AI to urge the reader to open a payment link. What is this risk called?** Choose one.

- **a.** A jailbreak written by the user in the prompt
- **b.** A hallucination produced by the language model
- **c.** Prompt injection through the email content
- **d.** Over-reliance on the summary by the reader

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ A jailbreak is a prompt the user writes to get around the AI's safeguards. Here the user asked for an ordinary summary; the instructions came from the email.
- **b** ❌ A hallucination is content the model makes up. The payment link instruction was planted by the sender, not invented by the model.
- **c** ✅ Instructions planted in content that Copilot processes, aimed at the AI rather than the reader, are a prompt injection (also called a cross-prompt injection attack).
- **d** ❌ Over-reliance describes a reader trusting output without checking it. The risk named here is the planted instruction itself.

**The concept.** Prompt injection is text hidden in a document, email or web page that tries to make an AI system follow the attacker's instructions instead of the user's.

**Why this is correct.** The harmful instruction arrived inside content that Copilot was asked to read, which is the definition of prompt injection. A jailbreak comes from the user's own prompt, and a hallucination is invented by the model.

**How to reason it out**

1. Find where the harmful instruction came from.
2. It came from the email, not from the user's prompt.
3. Instructions hidden in processed content are prompt injection.
4. Distinguish it from jailbreaks and hallucinations.

> **Exam tip:** Instructions hidden in content Copilot reads are prompt injection; instructions in your own prompt that try to bypass safeguards are a jailbreak.

</details>

📖 Learn this topic: [AB-730 Responsible AI and Data Protection: Copilot Risks, Verification and Sensitive Data](https://www.savemycert.com/revision/ai-business-professional/ab-730-responsible-ai-copilot-data-protection/?utm_source=github&utm_medium=readme&utm_campaign=ab-730-study-guide)

---

## Question 7

*Manage prompts and chats by using Microsoft Copilot*

**A sales manager asks Copilot Chat to "Write an email to the client." The draft is generic because Copilot doesn't know the email follows a missed delivery or who the client contact is. Which part of a good prompt is missing?** Choose one.

- **a.** Context
- **b.** Goal
- **c.** Source
- **d.** Expectations

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Context tells Copilot why you need the output and who is involved: here, the missed delivery and the client contact.
- **b** ❌ The goal, writing an email to the client, is already stated in the prompt.
- **c** ❌ A source is information or samples for Copilot to use, such as a file or emails. The problem described is the missing background and audience.
- **d** ❌ Expectations set how Copilot should respond, such as tone or format. They don't explain the situation behind the email.

**The concept.** Microsoft describes four parts of a prompt: goal (what you want), context (why and who is involved), source (information Copilot should use) and expectations (how it should respond).

**Why this is correct.** The prompt already states its goal. What Copilot lacks is the reason for the email and who it is for, which is exactly what context supplies. Source would point Copilot at material to use, and expectations would set tone or format; neither describes the situation.

**How to reason it out**

1. Find what the prompt already has: a goal.
2. Name what the draft is missing: the reason and the audience.
3. Match that to the prompt part that carries why and who: context.

> **Exam tip:** Goal = what, context = why and who, source = what to use, expectations = how to respond.

</details>

📖 Learn this topic: [Create and Manage Prompts in Microsoft Copilot: AB-730 Study Notes](https://www.savemycert.com/revision/ai-business-professional/ab-730-create-manage-copilot-prompts/?utm_source=github&utm_medium=readme&utm_campaign=ab-730-study-guide)

---

## Question 8

*Manage prompts and chats by using Microsoft Copilot*

**A project lead wants Copilot's summary of a status report to be a five-row table written in a formal tone. In Microsoft's guidance for writing prompts, which part of the prompt carries this requirement?** Choose one.

- **a.** Goal, which states the task to perform
- **b.** Context, which explains why and who for
- **c.** Source, which names material to use
- **d.** Expectations, which set how to respond

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ The goal is the task itself, summarizing the status report, not the shape or tone of the answer.
- **b** ❌ Context explains why the summary is needed and who is involved, not how it should look.
- **c** ❌ The source is the status report Copilot should use, not the format of the output.
- **d** ✅ Expectations describe how Copilot should respond, including format (a five-row table) and tone (formal).

**The concept.** In a Copilot prompt, expectations tell Copilot how to respond: tone, format, length and audience style.

**Why this is correct.** Format and tone are both about how the response should look and sound, which Microsoft calls expectations. The goal is the summary itself, the context is the reason and people involved, and the source is the report to use.

**How to reason it out**

1. Separate the task (summarize) from how the result should look.
2. Recognize table format and formal tone as response requirements.
3. Assign them to expectations.

> **Exam tip:** Tone, format and length belong in the expectations part of a prompt.

</details>

📖 Learn this topic: [Create and Manage Prompts in Microsoft Copilot: AB-730 Study Notes](https://www.savemycert.com/revision/ai-business-professional/ab-730-create-manage-copilot-prompts/?utm_source=github&utm_medium=readme&utm_campaign=ab-730-study-guide)

---

## Question 9

*Manage prompts and chats by using Microsoft Copilot*

**Last week Priya asked Copilot Chat to summarize a vendor contract. Today she wants to ask follow-up questions in that same conversation so Copilot keeps the earlier summary as context. What should she do?** Choose one.

- **a.** Paste her original prompt into a new chat and ask the follow-up there
- **b.** Select that chat in the Chats list in Copilot's navigation
- **c.** Open the contract in Word and ask the follow-up in the Copilot pane
- **d.** Open the saved prompts in the prompt gallery and run the original again

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ A new chat starts without the earlier conversation. Copilot would produce a fresh summary instead of continuing the one she already has.
- **b** ✅ Selecting a chat in the Chats list reopens it with its earlier prompts and responses, so she can reread it or continue it with the same context.
- **c** ❌ Copilot in Word works on the open document in a new interaction. It does not reopen the earlier Copilot Chat conversation.
- **d** ❌ Saved prompts store reusable prompt text, not conversations. Running it again starts a new chat rather than reopening the old one.

**The concept.** Previous Copilot conversations are kept in chat history and listed under Chats in the navigation pane.

**Why this is correct.** Copilot keeps your conversations in chat history. Selecting one in the Chats list opens it again with every earlier prompt and response, so new questions build on that context. Re-running the prompt, whether pasted or from saved prompts, starts a new conversation, and Copilot in Word is a separate interaction on the document.

**How to reason it out**

1. Note that she wants to continue an existing conversation, not repeat it.
2. Recall that chat history keeps each conversation and lists it under Chats.
3. Reject options that start a new conversation.
4. Choose reopening the chat from the Chats list.

> **Exam tip:** To pick up where you left off, reopen the chat from the Chats list instead of starting over.

</details>

📖 Learn this topic: [Manage Chats and Notebooks in Microsoft Copilot: AB-730 Study Notes](https://www.savemycert.com/revision/ai-business-professional/manage-copilot-chats-and-notebooks/?utm_source=github&utm_medium=readme&utm_campaign=ab-730-study-guide)

---

## Question 10

*Manage prompts and chats by using Microsoft Copilot*

**A user leaves the response option in Copilot Chat set to Auto. What does Auto do?** Choose one.

- **a.** Copilot decides for each prompt whether to answer quickly or reason longer
- **b.** Copilot sends each prompt to several models and shows how they compare
- **c.** Copilot chooses whether your work files or web results ground the reply
- **d.** Copilot uses its longest reasoning setting for each prompt you send it

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Auto is the default: Copilot answers simple requests quickly and spends longer reasoning on complex ones.
- **b** ❌ Comparing several models side by side is a separate research option, not what Auto does in Copilot Chat.
- **c** ❌ Grounding on work data or the web depends on Work IQ and your references, not on the response option.
- **d** ❌ That describes selecting Think deeper yourself. Auto only reasons longer when the prompt needs it.

**The concept.** Copilot Chat lets you choose how it responds: Auto (the default), Quick response for fast answers, and Think deeper for longer reasoning. Organizations may also enable specific models.

**Why this is correct.** Auto hands the choice to Copilot: a quick answer for a simple request, longer reasoning for a complex one. Always using the longest reasoning is what Think deeper does when you pick it. Grounding sources are controlled by Work IQ and what you reference, not by the response option.

**How to reason it out**

1. Recall that Auto is the default response option.
2. Recall that it adapts to how complex the prompt is.
3. Reject options that describe Think deeper or grounding controls.

> **Exam tip:** Auto lets Copilot pick quick or deeper reasoning per prompt; Quick response and Think deeper force one.

</details>

📖 Learn this topic: [Create and Manage Prompts in Microsoft Copilot: AB-730 Study Notes](https://www.savemycert.com/revision/ai-business-professional/ab-730-create-manage-copilot-prompts/?utm_source=github&utm_medium=readme&utm_campaign=ab-730-study-guide)

---

## Question 11

*Manage prompts and chats by using Microsoft Copilot*

**Marco uses Copilot Chat every day. The navigation pane only shows his most recent chats, and he needs a conversation from about two months ago. What should he do to find it?** Choose one.

- **a.** Open My Account and look through the Copilot activity history section
- **b.** Open the full history view and narrow the list with its filters
- **c.** Open Copilot Notebooks and look through each notebook's references
- **d.** Open the prompt gallery and look through the prompts he has saved

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ The Copilot activity history section in My Account is where you delete your Copilot history. It is not a list for reopening chats.
- **b** ✅ The full history view lists every conversation, and its filters narrow a long list so an older chat is quick to find.
- **c** ❌ A notebook's references are the files, pages and links added to it. Ordinary chats are not listed there unless he moved them into a notebook.
- **d** ❌ The prompt gallery holds reusable prompts. It doesn't keep the conversations those prompts produced.

**The concept.** Chat history keeps every conversation; the navigation pane shows recent chats and a full history view shows all of them with filters.

**Why this is correct.** Only recent chats fit in the navigation pane. Opening the full history (shown as all conversations or all chats) lists every chat and offers filters to narrow it. My Account's Copilot activity history is for deleting history, notebooks hold references and chats moved into them, and the prompt gallery holds prompts, not conversations.

**How to reason it out**

1. Identify that the chat is older than the recent list shows.
2. Recall that the full history view lists every conversation.
3. Use the filters there to narrow the list.
4. Reject places that hold prompts, references or deletion controls.

> **Exam tip:** Recent chats sit in the navigation pane; older ones are in the full chat history, where filters narrow the list.

</details>

📖 Learn this topic: [Manage Chats and Notebooks in Microsoft Copilot: AB-730 Study Notes](https://www.savemycert.com/revision/ai-business-professional/manage-copilot-chats-and-notebooks/?utm_source=github&utm_medium=readme&utm_campaign=ab-730-study-guide)

---

## Question 12

*Manage business content and collaboration by using Microsoft Copilot*

**A sales manager wants Copilot Chat to answer questions about customer accounts using the live records her team keeps in Salesforce, alongside her Outlook email. The answers must stay current without anyone exporting data by hand. What makes the Salesforce records available to Copilot?** Choose one.

- **a.** Turning on Work IQ in Copilot Chat with no other setup
- **b.** Turning on web search so Copilot can look up the Salesforce records
- **c.** A weekly Salesforce export to Excel that she attaches to each prompt
- **d.** A Copilot connector for Salesforce, enabled by her admin

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Work IQ grounds answers in her Microsoft 365 work data such as email, chats, meetings and files. A non-Microsoft system like Salesforce reaches Copilot through a connector.
- **b** ❌ Web search returns public web information. Private CRM records behind a sign-in aren't public web content.
- **c** ❌ Attaching an export would ground one answer, but the data goes stale between exports and someone has to export it by hand, which the requirement rules out.
- **d** ✅ Copilot connectors bring data from systems outside Microsoft 365, such as Salesforce, into Copilot experiences. Copilot can then cite those records in its answers, limited to what she can access in Salesforce.

**The concept.** Copilot connectors extend Microsoft Copilot to data that lives outside Microsoft 365, such as CRM, ticketing and wiki systems.

**Why this is correct.** Microsoft 365 content (mail, files, chats, meetings) is available through Work IQ, but systems like Salesforce, ServiceNow or Jira need a Copilot connector. Once a connector is available, Copilot Chat can answer from those records and cite them. Web search only covers public pages, and manual exports break the 'current, no manual work' requirement.

**How to reason it out**

1. Notice the data lives in a non-Microsoft system.
2. Recall that Work IQ covers Microsoft 365 data and connectors cover external systems.
3. Rule out public web search for private records.
4. Rule out manual exports because of the stated constraint.

> **Exam tip:** Data outside Microsoft 365 reaches Copilot through a Copilot connector.

</details>

📖 Learn this topic: [Draft and Analyze Business Content With Microsoft Copilot: AB-730 Study Notes](https://www.savemycert.com/revision/ai-business-professional/draft-analyze-business-content-microsoft-copilot/?utm_source=github&utm_medium=readme&utm_campaign=ab-730-study-guide)

---

## Question 13

*Manage business content and collaboration by using Microsoft Copilot*

**Two colleagues ask Copilot Chat the same question about a project tracked in Jira, which is connected through a Copilot connector. One colleague's answer mentions a confidential issue; the other's does not. What is the most likely reason?** Choose one.

- **a.** Copilot returns only the connector content each user can access in Jira
- **b.** Connector content appears only for the admin who configured the connector
- **c.** The second colleague did not type the word Jira anywhere in the prompt
- **d.** The issue was added to Jira after the connector's most recent sync

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Connectors respect the source system's permissions. If only the first colleague can see that issue in Jira, only that colleague's answer can include it.
- **b** ❌ Connector content is available to every user the connector is enabled for, filtered by each user's permissions. It isn't limited to the admin.
- **c** ❌ Naming the source can help focus a prompt, but Copilot already searches connected content. The difference here comes from access rights.
- **d** ❌ A sync delay would hide the issue from both colleagues equally. It doesn't explain why one of them sees it.

**The concept.** Copilot connectors enforce the permissions of the source system, so each user sees only what they can already access there.

**Why this is correct.** Each item a connector brings into Copilot carries the source's access rules. Copilot filters results per user, so two people asking the same question can get different answers. A sync delay would affect both users the same way, and connector content isn't reserved for the admin.

**How to reason it out**

1. Spot that the same prompt gives two users different content.
2. Recall that connectors keep source permissions.
3. Reject explanations that would affect both users equally.

> **Exam tip:** Copilot never widens access: connector answers are trimmed to what each user can see in the source.

</details>

📖 Learn this topic: [Draft and Analyze Business Content With Microsoft Copilot: AB-730 Study Notes](https://www.savemycert.com/revision/ai-business-professional/draft-analyze-business-content-microsoft-copilot/?utm_source=github&utm_medium=readme&utm_campaign=ab-730-study-guide)

---

## Question 14

*Manage business content and collaboration by using Microsoft Copilot*

**A project lead has a client meeting in an hour. From her Outlook calendar, she wants a summary of the documents, emails and chats related to that meeting without writing a prompt. What should she use?** Choose one.

- **a.** Open the meeting chat afterwards and read the intelligent recap on the Recap tab
- **b.** Open the meeting event and read the Copilot preparation insights at the top
- **c.** Open the meeting options and add the Facilitator agent to the event
- **d.** Join the meeting early and ask Copilot in the meeting to catch her up

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Intelligent recap summarizes a meeting after it has taken place. It has nothing to show for a meeting that hasn't started.
- **b** ✅ Outlook shows Copilot's preparation content at the top of the meeting event form, summarizing related documents, emails and chats before the meeting.
- **c** ❌ Facilitator works inside the meeting itself, posting the agenda, tracking time and taking notes. It doesn't brief her beforehand.
- **d** ❌ In-meeting Copilot summarizes what has been said in the meeting. Before anyone speaks there is nothing to catch up on, and the related emails and files are what she needs.

**The concept.** Copilot meeting preparation in Outlook gathers content related to an upcoming meeting and summarizes it at the top of the meeting event.

**Why this is correct.** Opening the meeting event in Outlook on the web or the new Outlook for Windows shows Copilot's preparation content at the top, with Show more for the full insights and suggested prompts to continue in chat. Intelligent recap, Facilitator and in-meeting catch-up all work on a meeting that is happening or has happened.

**How to reason it out**

1. Note the timing: the meeting hasn't started.
2. Match 'before the meeting' to Copilot's meeting preparation.
3. Rule out recap and in-meeting features, which need the meeting to happen first.

> **Exam tip:** Before a meeting, open the event in Outlook: Copilot's preparation insights summarize related content.

</details>

📖 Learn this topic: [Copilot in Teams Meetings: Facilitator, Intelligent Recap and Copilot Pages for AB-730](https://www.savemycert.com/revision/ai-business-professional/copilot-teams-meetings-facilitator-intelligent-recap-pages/?utm_source=github&utm_medium=readme&utm_campaign=ab-730-study-guide)

---

## Question 15

*Manage business content and collaboration by using Microsoft Copilot*

**A finance team wants Copilot to answer questions using figures from an external pricing system. The figures change many times a day, and the company's policy says this data must not be copied or indexed into Microsoft 365. Which kind of Copilot connector fits?** Choose one.

- **a.** Web search turned on, so Copilot looks up the figures as it answers
- **b.** A nightly CSV export of the figures saved to OneDrive, which users reference with /
- **c.** A synced connector configured once by an admin for the tenant
- **d.** A federated connector that uses the Model Context Protocol (MCP)

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Web search reaches public web content only. An internal pricing system isn't on the public web, so Copilot can't read its figures that way.
- **b** ❌ The export copies the data into Microsoft 365, which the policy forbids, and the figures go stale between exports.
- **c** ❌ A tenant-configured synced connector crawls the source and indexes its content into Microsoft Graph, which the policy forbids.
- **d** ✅ Federated connectors use the Model Context Protocol (MCP) to fetch data live from the source when a user asks. Nothing is indexed into Microsoft 365, which meets the policy and keeps figures current.

**The concept.** Synced connectors index external content into Microsoft Graph; federated connectors fetch it live through MCP and leave it in the source system.

**Why this is correct.** The deciding constraint is 'must not be copied or indexed into Microsoft 365'. A synced connector crawls content into the Microsoft Graph index, and a file export copies the data into OneDrive and goes stale between exports. Web search can't reach an internal system. A federated connector retrieves results live from the source when a user asks, so the source stays the system of record and the figures are as current as the source.

**How to reason it out**

1. Find the constraint: no copying or indexing into Microsoft 365.
2. Rule out options that copy data in: a synced index or an exported file.
3. Rule out web search, which can't reach an internal system.
4. Pick the connector type that fetches data live.

> **Exam tip:** Live or sensitive data that shouldn't be indexed: federated connector. Broad searchable indexing: synced connector.

</details>

📖 Learn this topic: [Draft and Analyze Business Content With Microsoft Copilot: AB-730 Study Notes](https://www.savemycert.com/revision/ai-business-professional/draft-analyze-business-content-microsoft-copilot/?utm_source=github&utm_medium=readme&utm_campaign=ab-730-study-guide)

---

## Question 16

*Manage business content and collaboration by using Microsoft Copilot*

**Two colleagues open Copilot's preparation insights for the same upcoming meeting. One summary mentions a budget spreadsheet and a recent email thread; the other mentions neither. What best explains the difference?** Choose one.

- **a.** Copilot builds each summary from the recap of the previous meeting in the series
- **b.** Copilot summarizes only the files that the organizer attached to the meeting invite
- **c.** Copilot summarizes only related content that each person has permission to access
- **d.** Copilot builds each summary from the prompts each person saved in Copilot Chat

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ An earlier recap can be part of the related content, but it would be the same for both colleagues and doesn't explain one seeing a spreadsheet the other can't.
- **b** ❌ Preparation draws on more than invite attachments, such as documents shared with attendees and earlier emails and chats, and the organizer's attachments would be the same for both colleagues.
- **c** ✅ Copilot prepares each person from the meeting content that person can access, so people with different permissions can get different summaries.
- **d** ❌ Saved prompts don't decide which meeting content gets summarized. The summary comes from related meeting content the person can access.

**The concept.** Copilot's meeting preparation respects permissions: each person's summary uses only related content that person can see.

**Why this is correct.** Microsoft states that Copilot only summarizes related meeting content you have access to, so other participants may see a different summary based on their own access. The budget spreadsheet and email thread are simply visible to one colleague and not the other.

**How to reason it out**

1. Notice the two summaries differ for the same meeting.
2. Ask what differs between two people: their access.
3. Recall that Copilot grounds answers in content the user has permission to view.

> **Exam tip:** Copilot never shows you meeting content you can't access, so summaries differ between people.

</details>

📖 Learn this topic: [Copilot in Teams Meetings: Facilitator, Intelligent Recap and Copilot Pages for AB-730](https://www.savemycert.com/revision/ai-business-professional/copilot-teams-meetings-facilitator-intelligent-recap-pages/?utm_source=github&utm_medium=readme&utm_campaign=ab-730-study-guide)

---

## Question 17

*Drive business outcomes by using agents*

**Before a client review, an account manager wants one briefing that pulls together what her team said about the client in recent emails and meetings plus the client's latest public news, with sources she can check. Which prebuilt agent fits?** Choose one.

- **a.** Researcher
- **b.** Writing Coach
- **c.** Analyst
- **d.** Idea Coach

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Researcher gathers information from your Microsoft 365 work data and enabled web sources and returns a structured summary with citations.
- **b** ❌ Writing Coach improves the clarity and tone of a draft. It doesn't collect the facts for the briefing.
- **c** ❌ Analyst works through structured data such as spreadsheets to find trends and build charts. A briefing from emails, meetings and news is research, not data analysis.
- **d** ❌ Idea Coach helps refine and stress-test ideas. It doesn't gather information from work data and the web.

**The concept.** Researcher is the prebuilt agent for multi-source research: it combines work content you can access with approved external and web sources and cites them.

**Why this is correct.** The task is to find and synthesize information from several places (team emails, meeting content, public news) and keep sources visible. That is Researcher's job. Analyst is for structured data, and the two coaches shape ideas or wording rather than gathering facts.

**How to reason it out**

1. Identify the work: gathering and combining information from many sources.
2. Note the need for citations.
3. Match it to Researcher.

> **Exam tip:** Gather and cite across work data and the web: Researcher.

</details>

📖 Learn this topic: [Prebuilt Microsoft Copilot Agents and Custom Agents: AB-730 Study Notes](https://www.savemycert.com/revision/ai-business-professional/prebuilt-microsoft-copilot-agents/?utm_source=github&utm_medium=readme&utm_campaign=ab-730-study-guide)

---

## Question 18

*Drive business outcomes by using agents*

**A market analyst asks Researcher for a competitor briefing. The report cites internal files and public web pages but nothing from the paid industry database her team subscribes to, which holds the most recent figures. What is the most likely reason?** Choose one.

- **a.** Researcher skips paid sources unless the request is run in Think deeper mode
- **b.** The organization hasn't made that subscription source available to Copilot
- **c.** Researcher was not given the figures she needs because she didn't attach a spreadsheet
- **d.** Researcher reads the work files she created herself but skips files shared by others

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Think deeper is a Copilot Chat response mode for reasoning through harder questions, not a Researcher setting, and no mode reaches a subscription source the organization hasn't made available. The public web pages in the report also show web access isn't the gap.
- **b** ✅ Researcher reaches external systems and subscription sources only when the organization has made them available, for example through a connector.
- **c** ❌ Attaching a file is optional context. It doesn't explain why a subscription database is missing from the sources.
- **d** ❌ Researcher uses work content she is allowed to see, including shared files. Her own files aren't the limit.

**The concept.** Researcher combines Microsoft 365 work data with approved external sources; a system or subscription the organization hasn't enabled is out of its reach.

**Why this is correct.** Microsoft lists this as a Researcher limitation: source access varies, and it can't access every external system or subscription source unless the organization has made it available. Internal files and web pages showing up proves the rest works; the paid database is simply not a source Copilot can reach yet.

**How to reason it out**

1. Note which sources appear: internal files and public web pages.
2. Note which is missing: a paid subscription database.
3. Recall that external systems must be made available by the organization.
4. Choose that as the reason.

> **Exam tip:** Researcher only reaches external and subscription sources the organization has enabled.

</details>

📖 Learn this topic: [Prebuilt Microsoft Copilot Agents and Custom Agents: AB-730 Study Notes](https://www.savemycert.com/revision/ai-business-professional/prebuilt-microsoft-copilot-agents/?utm_source=github&utm_medium=readme&utm_campaign=ab-730-study-guide)

---

## Question 19

*Drive business outcomes by using agents*

**A project manager asks Microsoft Copilot Cowork to prepare a project kickoff: draft an agenda, book an hour with the team next week and email everyone the agenda. How does Cowork carry out the request?** Choose one.

- **a.** It passes each step to a separate agent that the manager chooses before it starts
- **b.** It splits the request into steps and works through them, showing each step
- **c.** It drafts the agenda in the chat and leaves the booking and email to the manager
- **d.** It runs the steps at once in the background and reports just the final outcome

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Cowork loads the skills it needs on its own as the task proceeds. The manager doesn't pick an agent for each step.
- **b** ✅ Cowork breaks a request into steps and works through them one by one. Each step appears in the session, so the manager can follow along.
- **c** ❌ That describes Copilot Chat, which generates content for you to act on. Cowork takes the actions itself, such as booking the meeting and sending the email.
- **d** ❌ Cowork shows step-by-step updates such as 'Composing your email' while it works. The manager isn't left with only a final report.

**The concept.** Microsoft Copilot Cowork carries out multi-step work across Microsoft 365 by taking actions on the user's behalf.

**Why this is correct.** Cowork turns one request into a sequence of steps: draft the document, create the meeting, send the email. It works through them in order and shows each step in the session, pausing for approval before sensitive actions like sending. Copilot Chat would only draft the agenda for the user to act on.

**How to reason it out**

1. Notice the request spans several apps and actions.
2. Recall that Cowork plans the work as steps and carries them out.
3. Recall that each step is visible while Cowork works.
4. Reject options that leave the actions to the user or hide the steps.

> **Exam tip:** Cowork breaks a request into steps, does them, and shows you each step as it goes.

</details>

📖 Learn this topic: [Business Tasks With Microsoft Copilot Cowork: AB-730 Study Notes](https://www.savemycert.com/revision/ai-business-professional/microsoft-copilot-cowork-business-tasks/?utm_source=github&utm_medium=readme&utm_campaign=ab-730-study-guide)

---

## Question 20

*Drive business outcomes by using agents*

**A sales operations lead has two years of monthly sales in an Excel workbook. She wants a forecast for next quarter, a chart of the trend and a note on any unusual months, without building formulas herself. Which prebuilt agent should she use?** Choose one.

- **a.** Prompt Coach
- **b.** Researcher
- **c.** Analyst
- **d.** Writing Coach

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Prompt Coach helps her word a better prompt but doesn't run the analysis itself.
- **b** ❌ Researcher gathers and cites information across documents and the web. A forecast from a workbook is data analysis.
- **c** ✅ Analyst turns structured data into trends, forecasts, outliers and charts from plain-language questions, and it can run Python for the calculations.
- **d** ❌ Writing Coach improves written drafts. It doesn't calculate forecasts or build charts.

**The concept.** Analyst is the prebuilt agent for moving from raw, structured data to findings: trends, comparisons, forecasts, outliers and visuals.

**Why this is correct.** Everything she wants (a forecast, a trend chart, unusual months) comes from calculations over a spreadsheet. Analyst is built for that and needs no formulas from her. Researcher works on documents and web sources, and the coaches don't analyze data.

**How to reason it out**

1. Spot the input: structured data in a workbook.
2. Spot the outputs: forecast, chart, outliers.
3. Match data-to-insight work to Analyst.

> **Exam tip:** Spreadsheet in, forecast and chart out: Analyst.

</details>

📖 Learn this topic: [Prebuilt Microsoft Copilot Agents and Custom Agents: AB-730 Study Notes](https://www.savemycert.com/revision/ai-business-professional/prebuilt-microsoft-copilot-agents/?utm_source=github&utm_medium=readme&utm_campaign=ab-730-study-guide)

---

[← Back to the AB-730 study guide](README.md)
