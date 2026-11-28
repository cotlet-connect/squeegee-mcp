# Squeegee API integration and MCP server: connect Squeegee to ChatGPT, Claude and any AI agent

**Squeegee API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your Squeegee account.** Squeegee has no official MCP server and no ChatGPT or Claude app; its public API is in early access and support switches it on per account (checked 27 Nov 2026). Cotlet.dev connects your own signed-in Squeegee account to any AI agent, so you ask in plain words and the AI helps you replan the week after rain, chase overdue invoices, preview a price rise for a round and check Direct Debit mandates.

## What you can ask

> Move all jobs from Tuesday's round to Wednesday and Thursday keeping route order, and show me the customers who need a message.

> List jobs marked done yesterday whose invoice was not sent, and send them after I check the list.

> List overdue invoices by customer with days late and payment method, and draft the reminder for each.

> Check which new customers this month have no Direct Debit mandate and draft the message asking them to set it up.

> Create a quote for these three addresses with my standard window and gutter prices and show me the acceptance status of last week's quotes.

## What owners and admins of UK window cleaning and round based service businesses ask their AI to do in Squeegee

From owners and admins of UK window cleaning and round based service businesses' posts on Reddit, forums, review sites and the Squeegee help center (checked 27 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Replan the week after rain | "Move all jobs from Tuesday's round to Wednesday and Thursday keeping route order, and show me the customers who need a message." | When you ask |
| Invoices sent when the job is done | "List jobs marked done yesterday whose invoice was not sent, and send them after I check the list." | Daily |
| Chase unpaid invoices | "List overdue invoices by customer with days late and payment method, and draft the reminder for each." | Weekly |
| Direct Debit set up for new customers | "Check which new customers this month have no Direct Debit mandate and draft the message asking them to set it up." | When you ask |
| Quotes and acceptance | "Create a quote for these three addresses with my standard window and gutter prices and show me the acceptance status of last week's quotes." | When you ask |
| Price rise for the round | "Apply a 6 percent price rise to all customers on the Friday round from next month and list customers with custom prices that need a check." | When you ask |
| Making Tax Digital figures | "Pull this quarter's income and expenses for the HMRC submission and list items without a category." | Quarterly |
| Cash flow report for the month | "Show money collected, outstanding and failed Direct Debits this month against last month." | Monthly |
| Move my customers in from another app | "Check the CSV exported from CleanerPlanner for customers missing frequency or address and tell me what to fix before import." | Your own endpoint, called from a sheet or n8n |
| Staff jobs without prices | "Show which workers can see prices and which jobs have no worker assigned next week." | When you ask |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## Squeegee API

Squeegee opened its public API in early access in October 2026; it is not self-serve at first, support switches it on for your account and then owners and admins create keys under Admin, API (checked 27 Nov 2026). With Cotlet.dev you build your own Squeegee API: show your AI agent a job once in your signed-in Squeegee account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/squeegee

Endpoints you can build in a few minutes (none of them exists until you build it):

- `overdue-invoices`: Overdue invoices by customer with the days late and the payment method
- `replan-day`: Move a day's jobs to other days keeping route order, after your OK
- `price-rise-preview`: Preview a percentage price rise for a round before you apply it

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/overdue-invoices`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its Squeegee tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"squeegee":{"command":"uvx","args":["squeegee-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t squeegee-mcp .
docker run -i --rm -e COTLET_API_KEY squeegee-mcp
```

Tools: `squeegee_guide`, `squeegee_status`, `squeegee_open`, `squeegee_read`, `squeegee_click`, `squeegee_type`, `squeegee_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install squeegee-mcp        # or run it once: uvx squeegee-mcp connect
squeegee-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 squeegee_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 squeegee_agent.py status    # is Squeegee ready in your Cotlet.dev account
python3 squeegee_agent.py guide     # Squeegee screens and sign-in link
python3 squeegee_agent.py read      # open Squeegee, read the page, close the browser
python3 squeegee_agent.py tools     # list Cotlet.dev tools
python3 squeegee_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in Squeegee

These are real jobs Squeegee users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Squeegee account.

### Planner and rounds

#### Can ChatGPT or Claude replan the week in Squeegee after rain?

Yes. With Cotlet, ChatGPT or Claude reads Tuesday's round in your signed-in Squeegee planner, moves the jobs to Wednesday and Thursday keeping the route order, and lists the customers who need a message. Nothing moves until you say yes.

Ask your agent: "Move all jobs from Tuesday's round in Squeegee to Wednesday and Thursday keeping route order, then list the customers who need a message."

As an API endpoint: Yes. Do the replan once with your agent in Cotlet and save it as an endpoint, then call it from n8n, Make, Zapier or a script when rain is forecast.

#### Can ChatGPT or Claude show which of my workers can see prices in Squeegee and which jobs have no worker assigned?

Yes. With Cotlet, your agent reads Settings and User Settings in your signed-in Squeegee account to see which workers can see prices, then reads next week's jobs and lists the ones with no worker assigned. It only reads.

Ask your agent: "Show which Squeegee workers can see prices and list next week's jobs that have no worker assigned."

### Invoices and payments

#### Can ChatGPT or Claude send my Squeegee invoices when the job is done?

Yes. With Cotlet, your agent lists jobs marked done yesterday in your signed-in Squeegee account whose invoice was not sent, and sends them after you check the list. Nothing is sent until you say yes.

Ask your agent: "List Squeegee jobs marked done yesterday whose invoice was not sent. Show me the list, then send them after I say OK."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it every evening from n8n, Make or Zapier to get the list of unsent invoices.

#### Can ChatGPT or Claude chase unpaid invoices in Squeegee?

Yes. With Cotlet, your agent reads the outstanding invoices in your signed-in Squeegee account, lists them by customer with days late and payment method, and drafts a reminder for each. Nothing is sent until you say yes.

Ask your agent: "List overdue Squeegee invoices by customer with days late and payment method, and draft a short reminder for each."

As an API endpoint: Yes. Save the overdue list as an endpoint in Cotlet and call it every week from n8n, Make or Zapier, for example to post to Slack when an invoice is 7 days late.

#### Can ChatGPT or Claude check which new Squeegee customers have no Direct Debit and ask them to set it up?

Yes. Squeegee has Automatic payments for Direct Debit. With Cotlet, your agent lists this month's new customers with no mandate in your signed-in account and drafts the message asking each to set it up. Nothing is sent until you say yes.

Ask your agent: "List this month's new Squeegee customers with no Direct Debit mandate and draft a short message asking each to set it up."

#### Can ChatGPT or Claude give me a cash flow report for the month from Squeegee?

Yes. Squeegee reports have an Export button. With Cotlet, your agent reads your signed-in Squeegee reports and shows money collected, outstanding and failed Direct Debits this month against last month. It only reads.

Ask your agent: "Show Squeegee money collected, outstanding and failed Direct Debits this month against last month."

As an API endpoint: Yes. Save the report as an endpoint in Cotlet and call it on the first of each month from n8n, Make or Zapier to send it to your accounting tool.

### Quotes and price rises

#### Can ChatGPT or Claude create quotes in Squeegee and show me which ones were accepted?

Yes. With Cotlet, your agent creates a quote for each address in your signed-in Squeegee account with your standard window and gutter prices, and lists last week's quotes with their acceptance status. Nothing is created until you say yes.

Ask your agent: "Create a Squeegee quote for these three addresses with my standard window and gutter prices, then show the status of last week's quotes."

#### Can ChatGPT or Claude apply a price rise to a round in Squeegee?

Yes. Squeegee has a Price Change module. With Cotlet, your agent lists the customers on a round, shows the new prices and flags customers with custom prices that need a check. Nothing changes until you say yes.

Ask your agent: "Show a 6 percent price rise for all customers on the Friday round in Squeegee from next month and list customers with custom prices to check."

As an API endpoint: Yes. Save the preview as an endpoint in Cotlet and call it from n8n, Make or a script to send the new prices to Google Sheets before you apply them.

### Tax and bookkeeping

#### Can ChatGPT or Claude make my Making Tax Digital figures from Squeegee?

Partly. Squeegee shows Income Tax (MTD) figures and lets you export them. With Cotlet, your agent reads this quarter's income and expenses in your signed-in account and lists items without a category. Cotlet does not file with HMRC, so you submit.

Ask your agent: "Pull this quarter's income and expenses from Squeegee for my HMRC submission and list items without a category."

As an API endpoint: Yes. Save the quarterly read as an endpoint in Cotlet that returns JSON, and call it from n8n, Make or a script to fill your accounting sheet.

### Moving to Squeegee

#### Can ChatGPT or Claude help me move my customers into Squeegee from another app?

Partly. Squeegee's support helps with onboarding. With Cotlet, your agent checks the CSV exported from your old app, for example CleanerPlanner, for customers missing frequency or address, and can add customers in Squeegee one by one. Nothing is created until you say yes.

Ask your agent: "Check this CSV exported from CleanerPlanner for customers missing frequency or address and tell me what to fix before I import."

As an API endpoint: Yes. Save the CSV check as an endpoint in Cotlet and call it from n8n, Make or a script each time you export a new file.

## Questions from Squeegee users

**Does Squeegee have an API?**

Squeegee opened its public API in early access in October 2026; it is not self-serve at first, support switches it on for your account and then owners and admins create keys under Admin, API (checked 27 Nov 2026). With Cotlet.dev you build your own Squeegee API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/squeegee

**How do I connect Squeegee to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to Squeegee once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no Squeegee API key.

**Is there a way to use Claude with Squeegee?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own Squeegee account.

**Is there a Squeegee MCP server?**

Squeegee has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own Squeegee account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Does Squeegee have an API I can use for my window cleaning business?**

Squeegee opened its public API in early access in October 2026. It is not self-serve: you contact support, they switch it on for your account, then owners and admins create keys in Admin, API (checked 27 Nov 2026). Cotlet.dev works in your account in a browser with no wait.

**Does Squeegee have an official MCP server?**

Squeegee has no official MCP server. Cotlet.dev connects ChatGPT or Claude to your Squeegee account in a browser, without a developer.

## Find it on

- [Squeegee on Cotlet.dev](https://cotlet.dev/integrations/mcp/squeegee?utm_source=github&utm_medium=readme&utm_campaign=squeegee&utm_content=find)
- [PyPI package squeegee-mcp](https://pypi.org/project/squeegee-mcp/)
- [Odel](https://odel.app/modules/cotlet/squeegee)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/squeegee/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [ALLDATA MCP](https://github.com/cotlet-connect/alldata-mcp)
- [Mitchell 1 ProDemand MCP](https://github.com/cotlet-connect/mitchell1-mcp)
- [Identifix MCP](https://github.com/cotlet-connect/identifix-mcp)
- [Worldpac speedDIAL MCP](https://github.com/cotlet-connect/worldpac-mcp)
- [RepairLink MCP](https://github.com/cotlet-connect/repairlink-mcp)
- [PartsTech MCP](https://github.com/cotlet-connect/partstech-mcp)
- [Fullbay MCP](https://github.com/cotlet-connect/fullbay-mcp)
- [Shopmonkey MCP](https://github.com/cotlet-connect/shopmonkey-mcp)
- [HotSchedules MCP](https://github.com/cotlet-connect/hotschedules-mcp)
- [Homebase MCP](https://github.com/cotlet-connect/homebase-mcp)
- [Sling MCP](https://github.com/cotlet-connect/sling-mcp)
- [Tanda MCP](https://github.com/cotlet-connect/tanda-mcp)
- [Rotaready MCP](https://github.com/cotlet-connect/rotaready-mcp)
- [Clover MCP](https://github.com/cotlet-connect/clover-mcp)
- [Epos Now MCP](https://github.com/cotlet-connect/eposnow-mcp)
- [SpotOn MCP](https://github.com/cotlet-connect/spoton-mcp)
- [Olo MCP](https://github.com/cotlet-connect/olo-mcp)
- [SevenRooms MCP](https://github.com/cotlet-connect/sevenrooms-mcp)
- [MaidCentral MCP](https://github.com/cotlet-connect/maidcentral-mcp)
- [Launch27 MCP](https://github.com/cotlet-connect/launch27-mcp)
- [WinTeam MCP](https://github.com/cotlet-connect/winteam-mcp)
- [CleanTelligent MCP](https://github.com/cotlet-connect/cleantelligent-mcp)
- [Clean Smarts MCP](https://github.com/cotlet-connect/cleansmarts-mcp)
- [CleanerPlanner MCP](https://github.com/cotlet-connect/cleanerplanner-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/squeegee?utm_source=github&utm_medium=readme&utm_campaign=squeegee

Start free: https://cotlet.dev/signup?app=squeegee&utm_source=github&utm_medium=readme&utm_campaign=squeegee
