---
title: "Embed an AI agent in your product, powered by your MCP server"
tags: [New]
image: /docs/images/changelog/in-product-agent.png
---

<video src="/docs/images/changelog/in-product-agent.mp4" poster="/docs/images/changelog/in-product-agent.png" width="1472" height="736" autoplay loop muted playsinline aria-label="The agent chat widget in a travel app, calling the search_trips workflow of the MCP server"></video>

Your MCP server lets AI tools like Claude or Cursor run your API workflows. But most of your users don't work in an AI tool: they're in your product, on a dashboard, a booking form, a settings page. That's where they need help.

Bump.sh MCP servers can now also run as agents, embedded in your product. Your users ask in natural language. The agent runs your workflows, answers, and can even act on the page they're looking at. No MCP client on their side, no agent infrastructure on yours.

It's the feature we [teased last week](/product-updates/2026/11/27/docs-ai-assistant/): the AI assistant of your docs search runs on it.

## Define your tools once

Your workflows already define the tools of your MCP server. Turn on **Agent** in its settings, and the same workflows power an agent endpoint hosted by Bump.sh. Nothing to rewrite for the agent.

One definition, two ways in: AI tools connect to your MCP server, your users chat with the agent in your product. Both share the same secrets, the same access rules and the same [logs](/help/mcp-servers/logs/). Deploy a new version of your workflows, and both get it at once.

Choose the model behind the agent: Claude Haiku is included to try it out. For production, pick any model with tool calling from Anthropic, OpenAI, Mistral, Google and more, with your own API key.

## A chat widget in two lines

```html
<agent-widget endpoint="https://run.bump.sh/your-org/train-travel/agent"></agent-widget>
<script type="module" src="https://unpkg.com/@bump-sh/agent-widget"></script>
```

The [chat widget](https://github.com/bump-sh/agent-client/tree/main/packages/agent-widget) weighs under 12 kB gzipped, with no third-party dependency, and takes your colors and fonts. Try it against your own endpoint in the [playground](https://bump-sh.github.io/agent-client/), then copy the code.

## An agent that acts in your page

Your workflows call your API. Frontend tools let the agent act on the page itself: read the rows a user selected, fill a form, open a record. You declare a JavaScript function, and the agent decides when to call it. Add a confirmation label, and it offers a button instead of acting on its own. That's how [our own docs AI assistant](/product-updates/2026/11/27/docs-ai-assistant/) offers a button for each page worth reading.

## Built on an open protocol

The agent endpoint speaks [AG-UI](https://docs.ag-ui.com), the open protocol between agents and user interfaces. Use our widget, build your own interface with the headless client it runs on, or connect any AG-UI frontend, like CopilotKit. Both are open source in the [agent-client](https://github.com/bump-sh/agent-client) repository.

The agent is available as an add-on to the Pro plan. Turn it on in your MCP server settings, and learn more in the [help center](/help/mcp-servers/agent-chat-widget-headless-client/).

Built something with it? We'd love to see it: [hello@bump.sh](mailto:hello@bump.sh).
