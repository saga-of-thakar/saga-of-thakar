# From the supplier's dispatch to the paid invoice

How my team and I joined government e-way bill and e-invoice data, SAP and FASTag toll data, to show a large Indian manufacturer its goods and invoices before they arrived.

I led this work as a forward deployed engineer and product owner. Claude Code wrote much of the code. The client is not named, the figures that could identify it are left out, and the code is private.

## The problem

The leadership team described two pains.

1. **They wanted to know a day ahead which trucks were coming.** The unloading and security teams learned about a truck when it reached the gate.
2. **E-way bills expired while trucks waited outside the plant.** An e-way bill is the government permit to move goods, and it has an expiry time. When it runs out, someone must chase the supplier to extend it, and the truck waits.

Accounts payable had the same blindness one step later. It learned about an invoice when the PDF reached someone's inbox.

## The idea: the supplier has already told the government

In India, a large supplier must register each invoice with the government (the **e-invoice**), and must raise an **e-way bill** before most goods move. So the buyer does not need to wait for a PDF or a phone call. The facts already exist, with line items, vehicle number, distance and expiry.

```mermaid
flowchart LR
  EI[E-invoice feed<br>what was billed] --> L[(One data lake)]
  EW[E-way bill feed<br>what is moving, on which truck] --> L
  SAP[SAP<br>orders, gate entry, receipts, bookings] --> L
  L --> G[Goods view<br>expected, at the gate, received]
  L --> P[Payables view<br>received, booked, settled]
  EW -. vehicle number .-> F[FASTag API<br>toll gates crossed]
  F -.-> M[Route<br>on a map]
```

Solid lines were built and published to the client's workspace. Dotted lines are the FASTag part, which stayed a prototype. See story 3.

## Story 1: the feeds, and learning not to trust them

The first job was only to keep both feeds coming in. It sounds simple. It was not.

- **A feed can stop without an error.** The e-invoice feed stopped landing, and nobody was told. We found it by hand. So we built a screen that answered one question: is the data landing, completely and on time?
- **One "last updated" date hides the truth.** One day the feed added a year of history while its newest document did not move. So we show two dates: the newest document, and the last time anything was written.
- **"Inward" does not mean inward.** The e-way bill's supply type is written from the supplier's side. Goods coming to you are marked *outward*. Filtering on "inward" would have returned a few per cent of the real rows, and it would have looked fine.
- **The two feeds are never added together.** Most purchases appear in both. They are two views of the same goods.

## Story 2: will the truck make it before the permit expires?

The client asked for an "expected delivery" column. The easy answer was to divide the distance by 200 km a day.

**We decided not to show that.** The e-way bill already carries the government's own expiry, which allows for oversized cargo and for extensions. More important, an expiry is a fact and an arrival is a guess. A truck with five days left may arrive tomorrow. And an expiry has an action attached: call this supplier today.

So the screen sorted trucks by what to do: expired, expires today, expires tomorrow, cancelled, and no vehicle assigned yet. We also built a mail that listed the trucks still expected that day.

Then came the harder question: has this truck already arrived? No feed says so. The e-way bill data never marked a delivery as complete. We had to find the arrival in SAP, and got it wrong more than once:

| What we assumed | What was true |
|---|---|
| Match on the vehicle number | The same trucks return again and again. Many matches were **an earlier trip**. Only a gate entry after the e-way bill's date can count. |
| Every gate record is an arrival | The gate register also records goods **leaving**. About one match in five was a dispatch shown as an arrival. The fix was one rule: an arrival always names a supplier. |
| Both plants work the same way | One plant had a gate register that linked to receipts. The other recorded arrival in a different document. A call with the gate team settled what the data could not. |

There is also a limit no software removes. The government data reaches us about a day late, so short trips can arrive before their own data does. The screen says so.

## Story 3: FASTag, from a permit to a moving truck

An e-way bill tells you which truck. It does not tell you where the truck is. FASTag, India's electronic toll system, can. Given a vehicle number, an API returns the toll gates that truck has crossed in about the last three days, with times and locations.

We connected it to the vehicle number on the e-way bill and drew the route on a map. In a live review with the client, we picked a truck from the screen and saw that it had crossed four toll gates, and which one was the last. Estimating the arrival time from there, with live traffic, was the next step.

**It did not go into daily use.** It worked one truck at a time, and it was then paused. The API is charged per call, and tracking every truck all day needed a commercial decision first. Next time I would settle the cost before the demo, and call the API only for trucks that matter: a permit about to expire, or material the plant is short of.

The other limits: a truck that uses no toll road shows nothing, and the last toll crossed is not the current position.

## Story 4: the same data, seen by accounts payable

Once an e-invoice sits beside SAP, each invoice has a visible path: issued by the supplier, goods at the gate, goods received, booked, settled. Payables can see what is stuck, and where, without waiting for a PDF.

- **The join is not obvious.** The e-invoice carried no purchase order number, and SAP did not hold the e-invoice's reference number. We matched on the supplier's tax identity plus a cleaned-up invoice number. The number alone is not safe, because suppliers reuse numbers.
- **We threw away a clever engine.** We first guessed the purchase order line from rate and quantity. Then we checked it against what SAP had really booked. For the supplier we tested, its "exact" matches were wrong more often than right. SAP already held the answer. We had not looked.
- **Cleared is not paid.** An invoice can be closed against an advance or a return. Calling that "paid" would have been wrong.
- **Agents raise the issue, people decide.** A reviewer agent finds invoices that have waited too long and raises a card for the right person. It does not book or pay anything.

## Story 5: the checks around identity

The same approach, asking the source instead of the document, also covers suppliers. APIs can check a tax registration, a bank account and small-business status. Small-business status matters because Indian law limits how long you can take to pay those suppliers. I had earlier founded a business that sells this kind of verification API.

## What I would tell someone starting this

1. **Start from the network, not the PDF.** Reading documents is the backup.
2. **Build the "is the data landing?" screen early.** Every later number depends on it.
3. **Show facts with an action, not predictions that look like facts.**
4. **Test every match against the system of record** before anyone sees it.
5. **Talk to the person at the gate.** One phone call corrected what weeks of data had suggested.
6. **Price the API before you demo it.**

## What this page does not claim

I have no measured saving in money or hours that I can publish, so there is none here. The goods view and the payables view were published to the client's workspace. The FASTag tracking stayed a prototype.
