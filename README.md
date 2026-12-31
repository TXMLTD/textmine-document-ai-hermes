# TextMine Document AI for Hermes

Find the sentence that answers a question, preserve a CSV as ordered rows or check the dimensions of a search embedding. Use a short, non-sensitive selection you have permission to send to Sweden. The service operates independently of the TextMine platform. It cannot open a workspace, Vault, DataCase or local files.

**The Hermes plugin is free.** It uses Microsoft sign-in. You can skip the API key steps below if you only need the three preview tools.

## Get an API key for your own workflow

[Get a prepaid API key](https://documents.textmine.com/credits) for Sweden Central or East US. Sign in with a personal or work Microsoft account, buy a one-time US$10 pack plus applicable tax through Stripe, then choose **Create API key**. No Azure subscription is required.

Use this key with the [regional HTTP API](https://documents.textmine.com/guide), n8n or Dify. A prepaid balance is separate from the free Hermes allowance. It does not raise the plugin’s limits. Keep the key in your application’s secret store and out of Hermes prompts, plugin files and OAuth settings.

## Install the portable plugin

Use an up-to-date Hermes terminal with portable Agent Plugin and remote MCP support. This is a direct repository install. It is separate from the reviewed Hermes catalogue. Read the four files before you approve installation. For a fixed release add `--ref` followed by the full commit SHA to the install command.

```sh
hermes plugins install https://github.com/TXMLTD/textmine-document-ai-hermes
hermes plugins enable textmine-document-ai
```

## Connect in a terminal

If you already have this portable package installed and enabled, run the following in the same Hermes profile.

```sh
hermes mcp login textmine-eu
```

Sign in to Microsoft in your browser, check that the TextMine consent page says Sweden and authorise the free connection. Allow only the tools you need. Reopen the session if the tools are absent. Check that your configured `textmine-eu` points to `https://eu.documents.textmine.com/mcp`. A conflicting manual server can take precedence.

If you prefer a direct connection without this package, use the [Hermes MCP configuration guide](https://hermesagent.com/docs/user-guide/features/mcp) and run the following once in a terminal.

```sh
hermes mcp add textmine-eu --url https://eu.documents.textmine.com/mcp --auth oauth
hermes mcp test textmine-eu
```

Choose one setup. The direct connection provides tools without the bundled skill. Use a local browser callback for the terminal sign-in. A dashboard that requires a different callback may be unable to complete it.

## Try a synthetic example

> Use TextMine in Sweden to rank these passages for “When is payment due?” Return only the best match and quote the answer. A. Delivery takes four days. B. Payment is due within 30 days of the invoice date.

Expect B with the exact payment sentence. Check that the tool actually ran. A generated answer alone does not prove a successful connection.

| Operation | Provide | What comes back |
| --- | --- | --- |
| Rank | A question and 2 to 12 ordered passages | Indices and relevance scores |
| Read CSV | Pasted CSV with quotes and line breaks intact | Ordered rows, including empty cells |
| Embed | One excerpt of up to 4,096 characters | A TextMine search vector |

## What the package can do

The package contains a portable manifest, an MCP connection, one skill and this guide. It has no executable code, shell hooks, local file reader, automatic updater, analytics or background process. The commands above are for a person to run. Hermes handles the browser callback and stores the OAuth grant in the selected profile. The plugin never reads your credential files.

Sign-in uses Microsoft and TextMine. The sole MCP server is `https://eu.documents.textmine.com/mcp`. The remote operations are `textmine_document_ai_rerank`, `textmine_document_ai_get_all_tables` for pasted CSV only and `textmine_document_ai_embed`. Check the endpoint and approve only the excerpt you intend to send. The remote service can change independently of the installed files.

## Privacy and limits

TextMine receives the selected input over HTTPS in Sweden Central. Excerpts are processed in memory. Access records and usage counts are retained. Your client and model provider have separate histories and data policies. Use redacted examples. Never paste credentials, customer files or personal information.

The preview is free. It allows five attempts per identity per region per UTC day across clients, subject to a regional ceiling of 200 attempts. An attempt sent for processing counts even if it fails. You may incur separate charges from your own model provider. This package has no payment, subscription management or paid API tools. It needs no TextMine, Nous or OpenRouter API key.

Access lasts up to 30 days. To end access, [revoke the regional connection](https://eu.documents.textmine.com/connections) and clear the local sign-in with `hermes mcp logout textmine-eu`. Send only the error code and operation to support.

[Preview guide](https://documents.textmine.com/plugins) · [Privacy](https://documents.textmine.com/privacy) · [Terms](https://documents.textmine.com/terms) · [Support](https://documents.textmine.com/support)

© TextMine. All rights reserved.
