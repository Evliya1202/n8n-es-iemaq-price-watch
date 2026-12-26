# IeMaq Spain forklift & machinery price watch for n8n

**IeMaq (iemaq.interempresas.net) only.** Track weekly Spanish used forklift, pallet truck, crane, and metalworking equipment listings across 18 supported IeMaq categories (default: priced forklifts & pallet trucks).

Two details matter for Spanish equipment buyers:
1. **Location conflict alerts:** IeMaq listings sometimes display one city in the header (e.g. Madrid) and another in the equipment description (e.g. Tarragona). This workflow flags `locationConflict: true` in its own section so you confirm pickup location before quoting freight.
2. **Honest evidence gate:** Because IeMaq listings omit explicit VAT and fixed-price flags, cheaper Spanish offers route transparently into `review` rather than assuming `isAuction: false` equals a firm tax-matched quote.

**Free MIT template · Paid [IeMaq Spain Apify Actor](https://apify.com/evliya/es-iemaq-scraper).** At the example Starter rate of $2.70 per 1,000 results with zero start fee, 5 listings cost **$0.0135** (100 listings cost **$0.27/week**). Manual previews also incur Actor result charges.

[Workflow JSON](./workflow-es-iemaq-price-watch.json) · [Official 5-item example](https://apify.com/evliya/es-iemaq-scraper/examples/es-iemaq-scraper-task) · [Publication kit](./PUBLISH_KIT.md) · [Offline checks](./test/verify_workflow.mjs)

## Start in three steps

1. **Import & connect.** Download [workflow-es-iemaq-price-watch.json](./workflow-es-iemaq-price-watch.json) and choose **… → Import from File** in n8n. Create one **Header Auth** credential with name `Authorization` and value `Bearer <APIFY_TOKEN>`. Select it on **Start ES**, **Poll ES**, and **Read ES**.
2. **Preview once.** Keep delivery nodes disabled, run **Manual preview**, and inspect **Build brief → Output → JSON**. Previews never overwrite snapshots or send alerts.
3. **Configure & activate.** Edit **Watch settings** to choose any of the 18 supported IeMaq categories, `pricedOnly`, and `maxItems` (1–200). Invalid settings stop before any paid run. Activate for **Mondays at 08:00 Europe/Madrid**.

## Offline verification

```sh
node test/verify_workflow.mjs
```

## Use and disclosure

Evliya Studio maintains this free MIT template and the paid Apify Actor. Review applicable website terms, permissions, and privacy requirements before collecting or forwarding data.

[More Evliya Studio Actors](https://apify.com/evliya)
