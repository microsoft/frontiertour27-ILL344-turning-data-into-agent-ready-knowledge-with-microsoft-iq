@lab.Title

## Overview

You're a procurement analyst at Caldova, a fictional pharmaceutical company, during a busy week. A shipment ran above its temperature range, a supplier sent new invoice and quality records, and decisions about product CALD-201 are waiting in your inbox. Answering these questions takes context from many places, and you need to know which source each answer came from.

In this lab, you give AI agents that context with Microsoft IQ:

- **Web IQ**: real-time web guidance on handling shipment issues.
- **Fabric IQ**: Caldova's structured product and supplier data in Microsoft Fabric.
- **Work IQ**: your CALD-201 emails, meetings, and follow-ups in Microsoft 365.
- **Foundry IQ**: a knowledge base over Caldova's policy and supplier documents.

For each IQ, you first use it from a Python notebook, and then you add it as an MCP server in the GitHub Copilot app so you can ask it questions from a chat.

## Sign in to Windows

Sign in to the virtual machine with these credentials:

- **User name**: +++@lab.VirtualMachine(ILL344:Win11).Username+++
- **Password**: +++@lab.VirtualMachine(ILL344:Win11).Password+++

## Set up Visual Studio Code

### Open the lab folder

1. Open Visual Studio Code.
2. Select **File > Open Folder**, go to **Desktop**, select the **aitour-ILL344** folder, and then select **Select Folder**.
3. When prompted whether to trust the authors of the files, select **Yes, I trust the authors**.

### Verify environment variables

Your Azure resources, search indexes, Fabric items, Work IQ app registration, and sample emails are already created for you.

1. In Visual Studio Code, open the **.env** file in the main lab folder.
2. Verify that it includes values for these environment variables (among others):
    - *FOUNDRY_IQ_MCP_URL*
    - *FABRIC_ONTOLOGY_MCP_URL*
    - *FABRIC_DATA_AGENT_MCP_URL*
    - *WORK_IQ_ENTRA_APP_ID*

    If any are missing or empty, let a proctor know. You'll add **WEB_IQ_KEY** yourself in Exercise 1.

### Sign in to the Azure portal

1. Open the browser and go to +++https://portal.azure.com+++.
2. Sign in with your lab credentials:
   - **Username**: +++@lab.CloudPortalCredential(User1).Username+++
   - **Temporary Access Pass**: +++@lab.CloudPortalCredential(User1).AccessToken+++
3. If the **Stay signed in?** prompt appears, select **Yes**.

Keep the browser open. The next sign-ins reuse this session.

## Sign in to GitHub

1. In the browser, sign in to the GitHub enterprise organization for Skillable:

    +++https://github.com/enterprises/skillable-events/sso+++

You will be signed into a special account created for the lab environment, not your actual GitHub account.

## Set up the GitHub Copilot app

In the exercises, you will connect the GitHub Copilot app to each IQ so you can query it from a chat.

1. Open the **GitHub Copilot** app from the desktop shortcut.
2. Select **Sign in to GitHub**. If an installation process starts, wait for it to complete before continuing.
3. When the browser opens, select the lab GitHub account.
4. Paste the 8-digit code from the app screen.
5. Select **Authorize GitHub**.
6. Return to the **GitHub Copilot** app. On the next screen, leave the folder selection empty and select **Continue**. You will use the app for chat and VS Code for working with the lab folder.
7. Send a message to the agent in the chat box, such as:

    +++In 2 sentences, what does a procurement analyst at a pharmaceutical company do?+++

===
# Exercise 1: Web IQ

Web IQ grounds answers in real-time web content.

Shipment **SHIP-VC-1026-BOS-FRA** ran above its labelled temperature range. Before the distribution team reviews Caldova's own records, it wants real-time guidance from the web on handling temperature excursions (when a shipment goes outside its safe temperature range). You will call Web IQ through MCP to find that guidance as citable passages.

## Get your Web IQ key

A Web IQ account was created for you in your resource group. Create an API key for it in the Web IQ portal:

1. In the browser, go to +++https://webiq.microsoft.ai/profiles+++.
2. In the sign-in prompt, select your lab account.
3. In **Select an Azure Resource**, select your lab subscription for **Azure subscription**, and then select the resource that starts with **ill344-webiq-** for **Resource**. Select **Finish**.
4. If a dialog invites you to try Web IQ in a playground, select **Skip**.
5. Make sure you are on the **Key Management & API access** page. Under **Authentication > API Keys**, select **Create API key**. For the name, enter +++webiq+++, and then select **Create**. Copy the new key.

Then save the key so the notebook can use it:

1. In Visual Studio Code, open the **.env** file in the lab folder.
2. Add a new line at the end of the file, enter +++WEB_IQ_KEY=+++, and paste the key right after the equals sign, with no spaces or quotes.
3. Save the file.

## Call Web IQ from the notebook

1. In Visual Studio Code, open **src > notebooks > part1-web-iq.ipynb**.
2. Follow the notebook's instructions **from top to bottom** and run **Steps 1 to 5** in sequence. Wait for each cell to finish before starting the next. You list the Web IQ tools, search web pages and images, and then let Auto pick the right kind of evidence for each query.

> [!Hint] **Troubleshooting:** If code cells get stuck and keep spinning, try these remediation steps:
>
> 1. Select **Restart** from the notebook toolbar at the top. If that doesn't work:
> 2. Select **Developer: Reload Window** from the VS Code command palette. If that doesn't work:
> 3. Close VS Code completely and restart it. Reopen the lab folder and notebook. If cells still get stuck, let a proctor know.

## Use Web IQ in the GitHub Copilot app

1. In the GitHub Copilot app, select **Customize** from the sidebar, and then select **Add > MCP Server...**.
2. Enter these values:
    - **Server name**: +++web-iq+++
    - **Server type**: HTTP
    - **URL**: +++https://api.microsoft.ai/v3/mcp+++
3. Select **Add header**, and enter the name +++x-apikey+++. Switch to Visual Studio Code, copy the **WEB_IQ_KEY** value from **.env**, and then switch back to the app and paste it as the header value.
4. Select **Add server**
5. Switch to the **Installed** tab. Under **MCP Servers**, confirm that **web-iq** is toggled on and has a green check mark.
6. Select **+ New** from the sidebar and ask:

    +++Use Web IQ to find current guidance on what to check when a pharmaceutical shipment has a temperature excursion. Cite your sources.+++

===
# Exercise 2: Fabric IQ

Fabric IQ gives agents structured business data from Microsoft Fabric. Your Fabric workspace has a Caldova lakehouse, an ontology over medicinal products, active substances, and manufacturers, a supplier performance semantic model, and a published Fabric data agent that uses both the ontology and the semantic model.

Caldova's procurement team has found Meridian API Works invoice and quality evidence for lot **AUR-API-7**, which contains Caldovexine (**SUB-001**). The team needs two kinds of structured answers: which products and manufacturers are related to the substance, and how Meridian API Works' delivery performance is trending. You will query the Fabric IQ ontology and a Fabric data agent through MCP.

## Explore the Fabric data

Before calling Fabric IQ from code, explore the data and relationships in the Fabric portal. These items are already created for you. You don't need to create or edit them.

1. In the browser, go to +++https://app.fabric.microsoft.com+++ and sign in with your lab account.
2. Select **Workspaces** and open the workspace whose name starts with **CaldovaSupplyChain-**.
3. Open **CaldovaSupplierAnalytics**, then expand **Tables** to preview these tables:
    - **ActiveSubstance**, **MedicinalProduct**, and **ProductActiveSubstance**: find **SUB-001** and follow its ID through the linking table to a product.
    - **DimSupplier** and **SupplierPerformance**: find the **SupplierID** for Meridian API Works and look at a few of its weekly rows. Notice the **OTIF12moPct** and **BatchRejectionRatePct** columns.
4. Return to the workspace and open **CaldovaMedicinalProductOntology**. Inspect **MedicinalProduct**, **ActiveSubstance**, and **Manufacturer**, and the **contains** and **manufactures** relationships. The ontology gives business meaning to the table relationships.
5. Return to the workspace and open the **SupplierSM** semantic model. Explore the relationship diagram and follow the line from **SupplierPerformance** to **DimSupplier**. In the **Data** pane, expand **SupplierPerformance** and find the **Latest OTIF %** and **OTIF % Delta 4 Weeks** measures. For this step, focus on how the model turns weekly rows into ready-made metrics.
6. Return to the workspace and open **CaldovaSupplierDataAgent**. Review its data sources: **SupplierSM** and **CaldovaMedicinalProductOntology**. Open the agent's instructions to see which source answers which kind of question, and how it joins a manufacturer in the ontology to a supplier in **SupplierSM** by ID.
7. In the data agent's chat pane, ask:

    +++What are Meridian API Works' latest OTIF and batch rejection rate?+++

    Wait for the answer, then review the steps the data agent shows for it. Find the query it ran against **SupplierSM**.

**Trace the relationship:** Use **ProductActiveSubstance** to connect **SUB-001** to a medicinal product. Keep that relationship and Meridian API Works' rows available to compare with the notebook's answers.

## Call Fabric IQ from the notebook

1. In Visual Studio Code, open **src > notebooks > part2-fabric-iq.ipynb**.
2. Follow the notebook's instructions **from top to bottom** and run **Steps 1 to 6** in sequence. Wait for each cell to finish before starting the next.
    - **Steps 2 and 3** call the ontology's MCP endpoint. The **ask_ontology** answer takes 30 to 60 seconds.
    - **Steps 4 to 6** call the data agent's MCP endpoint with ranking and trend questions from **SupplierSM**.

> [!Hint] **Troubleshooting:** If code cells get stuck and keep spinning, try these remediation steps:
>
> 1. Select **Restart** from the notebook toolbar at the top. If that doesn't work:
> 2. Select **Developer: Reload Window** from the VS Code command palette. If that doesn't work:
> 3. Close VS Code completely and restart it. Reopen the lab folder and notebook. If cells still get stuck, let a proctor know.

## Use Fabric IQ in the GitHub Copilot app

You will add two MCP servers, one for the ontology and one for the data agent, and test each one before adding the next. Both sign you in with your Microsoft Entra account, so they don't need headers.

In Visual Studio Code, open the **.env** file in the lab folder and find **FABRIC_ONTOLOGY_MCP_URL** and **FABRIC_DATA_AGENT_MCP_URL**. Keep the file open so you can switch back to it when each URL is needed.

### Add the ontology server

1. In the GitHub Copilot app, select **Customize**, and then select **Add > MCP Server...**.
2. Enter these values, and then select **Add server**:
    - **Server name**: +++fabric-iq-ontology+++
    - **Server type**: HTTP
    - **URL**: switch to Visual Studio Code, copy the complete **FABRIC_ONTOLOGY_MCP_URL** value from **.env**, and switch back to the app to paste it. Copy only the URL after the first **=**, without surrounding quotes.
3. Switch to the **Installed** tab. Under **MCP Servers**, find **fabric-iq-ontology** and select **Sign in**. A Microsoft Entra sign-in page opens in the browser. Sign in with:

    > [!Help] **No sign-in page?** If you selected **Sign in** and the app keeps loading but no sign-in page appears, the page probably opened behind your other windows. Minimize the other windows **inside the lab virtual machine**, such as the GitHub Copilot app and Visual Studio Code, until you see it. Keep the outer browser hosting the Skillable lab open.

    - **Username**: +++@lab.CloudPortalCredential(User1).Username+++
    - **Temporary Access Pass**: +++@lab.CloudPortalCredential(User1).AccessToken+++

    At the **Enter Temporary Access Pass** screen, enter the pass above and select **Sign in**. Then return to the GitHub Copilot app.

4. Confirm that **fabric-iq-ontology** is toggled on and has a green check mark. If sign-in still fails, let a proctor know.
5. Select **New** and ask:

    +++Which Caldova medicinal products contain Caldovexine, and which manufacturers make it?+++

### Add the data agent server

1. Select **Customize**, and then select **Add > MCP Server...** again.
2. Enter these values, and then select **Add server**:
    - **Server name**: +++fabric-iq-data-agent+++
    - **Server type**: HTTP
    - **URL**: switch to Visual Studio Code, copy the complete **FABRIC_DATA_AGENT_MCP_URL** value from **.env**, and switch back to the app to paste it. Copy only the URL after the first **=**, without surrounding quotes.
3. On the **Installed** tab, find **fabric-iq-data-agent** and select **Sign in**. Complete the sign-in in the browser with the same lab credentials:

    > [!Help] **No sign-in page?** If you selected **Sign in** and the app keeps loading but no sign-in page appears, the page probably opened behind your other windows. Minimize the other windows **inside the lab virtual machine**, such as the GitHub Copilot app and Visual Studio Code, until you see it. Keep the outer browser hosting the Skillable lab open.

    - **Username**: +++@lab.CloudPortalCredential(User1).Username+++
    - **Temporary Access Pass**: +++@lab.CloudPortalCredential(User1).AccessToken+++

    At the **Enter Temporary Access Pass** screen, enter the pass above and select **Sign in**. Then return to the GitHub Copilot app.

4. Confirm that **fabric-iq-data-agent** is toggled on and has a green check mark. If sign-in still fails, let a proctor know.
5. Select **New** and ask:

    +++How did Meridian API Works' OTIF change over the last four weekly snapshots?+++

6. Expand the tool call results in the chat to find the **deepLinkUrl**. Navigate to that URL to see how the Data Agent came up with the answer.

===
# Exercise 3: Work IQ

Work IQ gives agents your Microsoft 365 work context: email, meetings, files, chats, and people. It always uses your own permissions.

Caldova's supply team has recent emails about Summit Dose equipment mapping, subcontractor approval, and delivery planning for **CALD-201**. You will use Work IQ to read that context as you, schedule the delivery decision, and send a follow-up.

## Read the source emails first

Your mailbox has three emails about CALD-201.

1. In the browser, go to +++https://outlook.office.com+++ and sign in with your lab credentials if prompted.
2. Open **Inbox** and search for +++CALD-201+++.
3. Skim these three sample emails before asking Work IQ about them:
   - **CALD-201 transfer checkpoint - equipment mapping approval needed**
   - **CALD-201 testing subcontractor - Piedmont evidence incomplete**
   - **Decision Friday: protect the CALD-201 April delivery**

## Call Work IQ from the notebook

1. In Visual Studio Code, open **src > notebooks > part3-work-iq.ipynb**.
2. Follow the notebook's instructions **from top to bottom** and run **Steps 1 to 11** in sequence, signing in with the lab account when prompted. Wait for each cell to finish before starting the next. Steps 1 to 7 only read data. Steps 8 to 11 **change your lab mailbox and calendar**, so check the result in Outlook after each one, as the notebook describes.

> [!Hint] **Troubleshooting:** If code cells get stuck and keep spinning, try these remediation steps:
>
> 1. Select **Restart** from the notebook toolbar at the top. If that doesn't work:
> 2. Select **Developer: Reload Window** from the VS Code command palette. If that doesn't work:
> 3. Close VS Code completely and restart it. Reopen the lab folder and notebook. If cells still get stuck, let a proctor know.

## Use Work IQ in the GitHub Copilot app

Work IQ is available as a plugin, so you install it instead of adding the MCP server yourself.

1. In the GitHub Copilot app, select **Customize**, and then select **Browse**.
2. Search for +++workiq+++.
3. Under **Plugins**, find **WorkIQ** from Microsoft ("Find answers across Microsoft 365 emails, meetings, documents, and Teams messages"), and select **Install**.
4. Switch to the **Installed** tab. Under **MCP Servers**, find **workiq** and select **Sign in**. A Microsoft Entra sign-in page opens in the browser. Sign in with:

    > [!Help] **No sign-in page?** If you selected **Sign in** and the app keeps loading but no sign-in page appears, the page probably opened behind your other windows. Minimize the other windows **inside the lab virtual machine**, such as the GitHub Copilot app and Visual Studio Code, until you see it. Keep the outer browser hosting the Skillable lab open.

    - **Username**: +++@lab.CloudPortalCredential(User1).Username+++
    - **Temporary Access Pass**: +++@lab.CloudPortalCredential(User1).AccessToken+++

    At the **Enter Temporary Access Pass** screen, enter the pass above and select **Sign in**. Then return to the GitHub Copilot app.

5. Confirm that **workiq** is toggled on and has a green check mark. If sign-in still fails, let a proctor know.
6. Select **New** and ask:

    +++Check my recent emails about CALD-201. Summarize the open actions, who owns them, and the deadlines.+++

    Confirm that Work IQ returns a summary of the sample emails.

===
# Exercise 4: Foundry IQ

Foundry IQ knowledge bases combine knowledge sources, such as search indexes and uploaded files, and use agentic retrieval to plan queries across them and return grounded answers with citations.

Caldova's distribution team needs to decide whether goods can be distributed after the temperature excursion on shipment **SHIP-VC-1026-BOS-FRA**. Now you will query a Foundry IQ knowledge base over Caldova's own documents to investigate what happened and find the final distribution decision.

## Inspect the documents before running code

Your Foundry IQ service already has two indexes of Caldova supplier and sourcing documents. Look at what's indexed and compare it with the original files before you build knowledge bases over them.

1. In the Azure portal, search for +++ill344-search+++ in the top search bar and select your Foundry IQ service (it will look like *ill344-search-.....*).
2. Select **Search management > Indexes**. Note the two indexes, **supplier-evidence** and **sourcing-documents**, and their document counts. Each document is a chunk of a source file. If either index is missing or empty, ask a proctor before continuing.
3. Open **supplier-evidence**, then open **Search explorer**. In the search text box, enter +++SHIP-VC-1026-BOS-FRA+++ and select **Search**. Inspect a result's **chunk**, **title**, **blob_path**, and page-number fields.
4. In File Explorer, open **Desktop > aitour-ILL344 > data > caldova > pdfs**. Open **TL-VCL-1026.pdf** and **EXC-VC-1026-04.pdf** in Microsoft Edge. Find the temperature record and the disposition evidence.
5. Finally, open **CAL-POL-PUR-001.pdf** from the same folder and find an approval or escalation rule. Unlike the shipment records, this policy is not in either pre-created index. The notebook will introduce a file knowledge source and upload the policy directly.

**Compare the records:** Follow the shipment identifier from the temperature logger to the investigation report. Find both the initial quarantine status and the final disposition. Keep these records open to check whether the generated answer distinguishes the two stages.

## Call Foundry IQ from the notebook

1. In Visual Studio Code, open **src > notebooks > part4-foundry-iq.ipynb**.
2. Follow the notebook's instructions **from top to bottom** and run **Steps 1 to 9** in sequence. Wait for each cell to finish before starting the next. You create a knowledge base over the uploaded policy file, then create **caldova-supply-chain-knowledge-base** over the policy and both indexes, and ask it about the shipment.

> [!Hint] **Troubleshooting:** If code cells get stuck and keep spinning, try these remediation steps:
>
> 1. Select **Restart** from the notebook toolbar at the top. If that doesn't work:
> 2. Select **Developer: Reload Window** from the VS Code command palette. If that doesn't work:
> 3. Close VS Code completely and restart it. Reopen the lab folder and notebook. If cells still get stuck, let a proctor know.

## Verify what you built in the portal

1. Return to your Foundry IQ service. Select **Agentic retrieval > Knowledge bases** and refresh the list.
2. Find **caldova-policy-knowledge-base** and **caldova-supply-chain-knowledge-base**. Inspect their knowledge sources. The first uses the policy file. The second uses that file plus **supplier-evidence-knowledge-source** and **sourcing-documents-knowledge-source**.
3. Select **Agentic retrieval > Knowledge sources**. Compare **file-docs-knowledge-source**, which the service indexed for you from the uploaded policy file, with **supplier-evidence-knowledge-source**, which points to the index you inspected earlier.

## Use Foundry IQ in the GitHub Copilot app

The knowledge base MCP endpoint uses a Search query key. First find the key in the Azure portal:

1. Go back to the Azure portal in the browser.
2. Search for +++ill344-search+++ in the top search bar, and open the Foundry IQ service in your resource group.
3. Select **Security + networking > Keys**, and locate a key under **Manage query keys**. Keep this page open.

In Visual Studio Code, open the **.env** file in the lab folder and find **FOUNDRY_IQ_MCP_URL**. It points to **caldova-supply-chain-knowledge-base**, which you created in the notebook. Keep the file open. You will switch between the app, Visual Studio Code, and the portal to copy and paste each value when it is needed.

Then add the MCP server:

1. In the GitHub Copilot app, select **Customize**, and then select **Add > MCP Server...**.
2. Enter these values:
    - **Server name**: +++foundry-iq+++
    - **Server type**: HTTP
    - **URL**: switch to Visual Studio Code, copy the complete **FOUNDRY_IQ_MCP_URL** value from **.env**, and switch back to the app to paste it. Copy only the URL after the first **=**, without surrounding quotes.
3. Select **Add header**, and enter the name +++api-key+++. Switch to the Azure portal's **Keys** page, copy a key under **Manage query keys**, and switch back to the app to paste it as the header value.
4. Select **Add server**, and then switch to the **Installed** tab. Under **MCP Servers**, confirm that the server is toggled on and has a green check mark.

Then select **New** and ask:

+++Compare Summit Dose's documented CALD-201 commitments across its Caldova RFP response, agreement amendment, and purchase order.+++

