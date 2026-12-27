# Russian DC Observatory

![Russian DC Observatory overview of blocked services inside Russia with provider and test data](assets/russian-dc-observatory-desktop.png)

Live: [logicencoder.com/russian-dc-observatory](https://logicencoder.com/russian-dc-observatory/)

Is a service in Russia down, is it blocked, or is somebody only complaining? Incident reports, announcements of the providers and measurements of website access each answer a different question.

Russian DC Observatory is a public web page that puts them next to each other and keeps the sources visible: which services are blocked inside Russia, what the providers say about their own incidents, where the data centres are, and how the Internet of the whole country is doing. A complaint is not taken as proof of an outage, and neither is a missing measurement.

## Tech stack

| Layer | Technologies |
|---|---|
| Data collection | Python; SQLite |
| Public page | WordPress plugin in PHP; JavaScript; HTML; CSS; SVG |
| Sources | OONI, RIPE Atlas, Cloudflare Radar, RouteViews, OpenStreetMap, status pages of the providers |

## Blocked services

The Overview follows 14 services, 5 of them hosted in Russia and 9 outside. For each one you see how many of the tests made by OONI volunteers inside Russia had a problem. From half of the tests up it is likely blocked, under that there are some anomalies, and with fewer than ten tests the page says unknown, because so few of them prove nothing.

Next to it are the incidents the providers declared themselves. When both say the same thing, you can believe it more. When they don't, that is interesting too.

## Providers

![Russian DC Observatory providers with their access tests, incidents, network anchors and facilities](assets/russian-dc-observatory-providers-desktop.png)

Thirteen providers are here, seven that operate from Russia and six from elsewhere to compare them with. If a Russian provider looks bad and the others look the same, the problem is probably not in the provider.

Open one and you get its own page: the tests hour by hour, its measurement anchors in the RIPE Atlas network, the incidents it declared and its facilities. The table can be downloaded as CSV.

## Data centres

![Russian DC Observatory map of Russia with data centre facilities by place](assets/russian-dc-observatory-facilities-desktop.png)

The map has 61 facilities in 20 places, taken from OpenStreetMap. Filter them by place or by provider, or search for a name. It tells you where a building is and whose it is. It does not tell you if it works, nobody measures that here, and the page says so.

## The Internet of the whole country

![Russian DC Observatory view of the Russian Internet: access tests, traffic and routing](assets/russian-dc-observatory-russia-internet-desktop.png)

Sometimes it is not one service but the whole country. Here you have the tests for all of Russia, the traffic and the outages noted by Cloudflare Radar, and the routing from RouteViews: how many address blocks the Russian networks announce, how well the rest of the world sees them and through whom they are connected.

These are separate signals and they stay separate. You compare them yourself and don't get one health score that nobody can explain.

## Limits of the data

Methodology explains every rule, where each number comes from and under which licence. What is unknown is marked as unknown. It does not look like "works" and it does not look like "failed", so a gap doesn't quietly turn into a conclusion.

It puts together what was observed. Why it happened is another matter, above all when there are not enough tests.

---

Private code: [russian-dc-observatory](https://github.com/logicencoder/russian-dc-observatory)

See [REPOS.md](REPOS.md) for the related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
