# EVE — Open delivery for urgent earthquake imagery

Team 7 prototype for EDGE CASE Sydney, 14 December 2026.

EVE demonstrates how an urgent request for satellite imagery can be evaluated across two authorised ground-station providers. The scenario takes inspiration from Japan’s 2024 Noto Peninsula earthquake. Station availability, data capacities and timing are simulated.

## Run the demo

Download the repository and open [index.html](index.html) in a browser. The demo is a single offline file and needs no build step, external assets or credentials.

1. Choose **Normal capacity**. Station B delivers a usable image at T+27, before the T+30 deadline.
2. Choose **Shorten Station B’s window**. B can carry only 300 MB of the required 600 MB. EVE reports that no route is on time and shows Station A as the T+55 alternative.
3. Select **Test all three layers** to show 13 checks grouped into image ranking, simulated app/receiver compatibility and delivery scheduling.

The three panels show the ranked synthetic tiles, profile eligibility and station decision. The selected tile is passed into the scheduler. The compatibility layer checks mock profile metadata and does not run on actual flight hardware.

The timeline includes five assumed minutes of ground processing for each viable route. The prototype demonstrates the routing decision and audit trail with local data. It does not contact satellites or ground-station services.

[Read the full proposal](PROPOSAL.md)

## Imagery attribution

The analyst preview includes a [historical Noto Peninsula Landsat image](https://science.nasa.gov/earth/earth-observatory/earthquake-lifts-the-noto-peninsula-152350/) acquired on 17 January 2024, by Lauren Dauphin for NASA Earth Observatory using U.S. Geological Survey Landsat data. It is a visual reference for the scenario. The radar package and downlink are simulated. The [image’s public-domain attribution](https://commons.wikimedia.org/wiki/File:Japaneq_oli_20240117_lrg_noto_peninsula.jpg) is separate from the MIT licence for the project code.

## Licence

[MIT](LICENSE)
