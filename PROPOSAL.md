# Team 7 — EVE
## Open delivery for urgent earthquake imagery

EDGE CASE Sydney · 14 December 2026
Submission due 5:00 pm Sydney time · PowerPoint and PDF · Five-minute pitch including setup · Four-minute Q&A

**One line.** EVE prioritises urgent satellite imagery onboard and coordinates delivery across authorised ground-station providers so a response team can get usable data before its next inspection decision.

## 1. Problem and value

> I grew up in Taiwan, where earthquakes are part of life. After a quake, one of the first questions is which roads we should check first. After Japan’s 2024 Noto Peninsula earthquake, JAXA used a radar satellite built by Mitsubishi Electric to assess the damage. That gave us a practical question: once the satellite has captured the area, can we get the most urgent part of that observation to the response team before it decides which road to inspect first?

Our first user is a regional disaster-response analyst helping decide where to send a road inspection crew. In our simulated scenario, there is a report of a possible landslide near a road serving an affected community. A suitable radar observation is already onboard, but the existing downlink route cannot deliver a usable product before the analyst’s decision deadline.

| What already exists | What EVE will test |
|---|---|
| Mitsubishi Electric developed and manufactured ALOS-2. JAXA used it for emergency observation after the Noto earthquake and supplied analyses to disaster-management organisations. Mitsubishi Electric was also the prime contractor for ALOS-4. [JAXA Noto case][noto] · [Mitsubishi Electric satellite programme][melco] | Given a suitable observation already onboard, can the data covering a priority road corridor be placed first in the downlink queue? |
| JAXA’s BOUSAI Interface already supports emergency observation and product requests. JAXA also participates in international disaster data sharing. [JAXA disaster management][bousai] | Can an analyst’s corridor, minimum usable data requirements and deadline stay attached to the request through delivery? |
| Infostellar and Antaris already support ground-station scheduling across providers. [Infostellar][stellar] · [Antaris][antaris] | Can two eligible providers evaluate the same urgent request, preserve its authorisation and give a reliable answer about whether the deadline can be met? |

Noto provides the real-world context. The road request, timing and delivery conditions in our demonstration are simulated.

## 2. Solution concept

| Layer | Function |
|---|---|
| **Score onboard** | Prioritise data covering the requested or preconfigured road corridor using location, capture time and available quality indicators. Begin with a transparent ranking rule. Add sensor-derived scores only where the onboard data and processing budget support them. |
| **Schedule on the ground** | Compare compatible, authorised contact windows and available downlink capacity. Request the route expected to deliver the required package first, including ground processing. The provider confirms the booking and retains operational control. |
| **Check compatibility before deployment** | Test the onboard application against a published satellite profile. Confirm ground-station capability and mission authorisation separately before a station becomes eligible. |

Authorised users can discover retained imagery in a catalogue and request later retrieval while it remains available. If no route meets the deadline, EVE reports the earliest late option and explains the constraint.

## 3. Architecture and demonstration

**Onboard.** The satellite captures, prioritises, queues and retains imagery. The demonstration assumes the priority corridor is already configured. A new instruction that must reach the spacecraft waits for an uplink if it is out of contact.

**On the ground.** EVE receives the analyst’s request, compares providers, requests a booking and records the result. After downlink, the ground processing service produces an analyst-ready data package with its capture time, coverage and provenance.

### One request, two providers, one deadline

The analyst needs a usable radar product covering a defined road segment by **T+30**. Both routes are evaluated against the **same data package and quality requirement**.

| Route | Downlink starts | Downlink completes | Product ready for analyst | Outcome |
|---|---:|---:|---:|---|
| Station A, existing route | T+40 | T+50 | T+55 | Misses the deadline |
| Station B, second authorised provider | T+12 | T+22 | T+27 | Meets the deadline |

All times are illustrative. Each route includes the same assumed five minutes of ground processing. The processing time is a demo input rather than an operational benchmark.

**Live sequence.** Submit the request and show B confirming the booking. Then shorten B’s window until it cannot deliver the required package. EVE displays **“No eligible route meets the deadline”**, explains why B was rejected and shows A as the earliest late route.

**Result to demonstrate.** Under the simulated conditions, adding an eligible provider changes whether the same request can meet its deadline. A real pilot will test whether this happens often enough to improve inspection decisions.

## 4. Open ecosystem and interoperability

- **Compatibility profiles and test reports** describe the onboard app’s runtime needs and participating satellites’ capabilities. Ground-station profiles describe receiving capabilities and mission eligibility.
- **STAC catalogue and retrieval interface** let authorised users discover retained observations and request the data they need.
- **Scheduling interface and priority agreements** let providers publish capacity, accept or decline bookings, and apply pre-agreed rules for urgent requests. EVE records who requested and approved priority and why each route was selected or rejected.

A third provider can integrate through an adapter, validate against the same test cases and agree which missions it can serve. The analyst keeps the same request format. The proposed security controls include app-signature verification before deployment, data-integrity checks upon receipt, authenticated access and an audit trail.

Mitsubishi Electric co-founded the Digital Space Consortium, which is developing the Digital Space Interface for onboard processing. EVE applies that direction to a practical earthquake-response workflow. Its prototype interfaces are proposals for testing with participating operators. [Digital Space Consortium][dsc]

## 5. Feasibility, pilot and business model

**First pilot.** One road authority or regional disaster-response organisation, one satellite operator and two pre-integrated ground-station providers. Start with a historical earthquake replay. An analyst defines the road corridor, the deadline and the minimum usable product. Compare the existing delivery path with EVE using the same observation, data requirements and processing assumptions.

**Success measures**

- Time from capture to the first usable product in the analyst’s hands.
- Share of requests that meet the analyst’s deadline.
- Whether earlier data changes which road the analyst recommends inspecting first.

**Feasibility conditions.** A suitable observation must already be available onboard. The alternate provider must be compatible, authorised and able to book the window. The resulting product must support the analyst’s review alongside field reports. Onboard processing time, power and real delivery performance require testing with operators. The response team retains authority over inspection and road-access decisions.

**Commercial pathway.** The proposed first buyer is a road authority or infrastructure operator with inspection responsibilities. A paid pilot would test the operational value and willingness to pay. If the pilot supports it, an integration subscription and usage-based delivery charges could fund the service, with participating ground stations paid for capacity under agreed terms.

**Expansion.** Reuse the same interfaces for rail and power inspections, bushfire response or mine monitoring. Each use case defines its own minimum usable product and decision deadline.

## 6. Pitch and close

| Time | Content |
|---|---|
| 0:00–0:30 | Taiwan opening, Noto and Mitsubishi Electric |
| 0:30–1:05 | Existing capabilities and the decision EVE supports |
| 1:05–1:50 | Score, schedule and compatibility |
| 1:50–2:55 | Live demo: B meets the deadline, then loses capacity |
| 2:55–3:50 | Shared interfaces, provider control and auditing |
| 3:50–4:20 | Pilot, buyer and success measures |
| 4:20–4:30 | Close |

> **“The analyst’s request stays the same, even when the ground station changes. EVE shows what can arrive in time, and why.”**

**Team responsibilities.** JJ leads scoring, architecture, data and the demo. Sebastien leads compatibility testing and onboard constraints. Rifa leads scheduling, feasibility and the pilot. Tasneef’s role is to be confirmed.

[noto]: https://www.satnavi.jaxa.jp/en/news/2024/05/14/9277/index.html
[melco]: https://www.mitsubishielectric.com/bu/space/satellite/observation/index.html
[bousai]: https://earth.jaxa.jp/en/application/disaster/index.html
[stellar]: https://guide.stellarstation.com/about-gsaas-and-stellarstation.html
[antaris]: https://docs.antaris.space/ground-communications
[dsc]: https://digitalspace.world/
