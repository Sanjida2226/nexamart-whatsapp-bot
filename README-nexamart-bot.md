# NexaMart WhatsApp Bot — ki ache, ki korte hobe

## Ei folder e ja ache (shob ready)
- `Products.csv` — NexaMart er 30 ta product (15 category te 2 ta kore), dam ar stock
  NexaMart er asol data.js er sathe milano — shob naam, dam ar stock thik ache.
- `FAQ.csv` — 10 ta prosno-uttor: delivery charge, COD, return, BLACK20.
- `Orders.csv` — order save korar khali sheet (header ready).
- `nexamart-whatsapp-bot-workflow.json` — n8n e import korar moto workflow.
  Node order: Webhook → Normalize Message → Text Only? → AI Agent (Gemini +
  Memory) → Google Sheets (Products / FAQ pore, Orders e lekhe) → HTTP Request
  (Riwhap diye reply pathay). Eita 10-step plan er Step 7 er sathe mile ache.
- `nexamart-system-prompt.txt` — bot er Bangla system prompt (workflow teo bosano ache).

## Import korte (2 minute)
1. n8n kholo → Workflows → ... → Import from File → ei `.json` file ta dao.
2. Niche 3 ta jinish bosate hobe — egula shudhu tumi parba, karon egula tomar account:
   a. **Google Sheet ID** — Products.csv, FAQ.csv, Orders.csv diye ekta Google
      Sheet banao (3 ta tab). Sheet er link theke ID ta niye 3 ta Google Sheets
      node e `PASTE_YOUR_GOOGLE_SHEET_ID_HERE` er jaygay bosao. Tarpor n8n e
      Google Sheets credential connect koro.
   b. **Gemini API key** — Google AI Studio theke free key niye "Gemini Chat
      Model" node er credential e bosao.
   c. **Riwhap send URL** — "Send Reply via Riwhap" node er URL ekhono khali
      ache (`https://REPLACE-WITH-RIWHAP-SEND-URL`). Riwhap er dashboard e je
      send-message URL ar API key dey, oita ekhane bosao. Video te je screen e
      Riwhap er webhook/API dekhano hoise, okhan thekeo copy korte parba.
3. Webhook node er Test URL ta Riwhap er Webhook Events e bosao (Step 9).

## Test korte
1. WhatsApp theke "hi" pathao — reply ashle line thik ache.
2. Ekta pura order dao (product + naam + number + address + bKash TrxID) —
   Orders tab e row save holo kina dekho.
3. Sob thik thakle Production URL bosiye Publish chap dao (Step 10).

## Mone rakhba
- Je number bot e connect korba, oi number ar normal WhatsApp e cholbe na —
  alada number use koro.
- n8n Cloud sudhu 7 diner trial — tarpor paid lage. Eita video r rasta.
- Bot bKash payment verify kore na — sudhu TrxID ta likhe ney. Chobi ba
  voice message diye order nite pare na.
- ShopNest er jonno chaile sudhu dokan er naam ar sheet ta bodle nilei hobe.

## Ki check kora hoise, ki hoi nai
- Check kora: JSON thik ache, shob node er connection thik ache, sheet er
  naam ar column gula CSV r sathe mile ache, 30 ta product er dam/stock
  NexaMart er asol data r sathe milano.
- Check kora hoi nai: live test — n8n, Riwhap ar Business WhatsApp account
  chara bot chalano jabe na, tai "hi" pathiye test ta ekhono baki. Riwhap er
  send URL ta public docs e pai nai bole andaje likhi nai — oita tomar
  dashboard theke bosate hobe.
