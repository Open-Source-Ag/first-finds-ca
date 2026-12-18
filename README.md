# First Finds California

**English:** [FirstFindsCA.org](https://FirstFindsCA.org) | **Español:** [PrimerosHallazgosCA.org](https://PrimerosHallazgosCA.org)

A community early warning network for glassy-winged sharpshooter and the South American tomato leafminer (*Tuta absoluta*), built around one phone photo taken in the moment by people who work with grapes, citrus, nursery stock, and tomatoes.

**Status, December 2026:** Planning and proof of concept. Landing pages are live, and we are preparing a proposal for the Invasive Species Council of California's Proposition 4 Invasive Species Grant, due January 8, 2027. We plan to start with three pilot sites and will set launch timing after the proposal is submitted.

## The two pests

**Glassy-winged sharpshooter** is already present in parts of California. It feeds on grapes, citrus, nursery stock, and landscape plants, with crape myrtles as a favored landscape host. Because it is here now, every reporting site has a reason to watch and report today.

**South American tomato leafminer** is a moth California is watching for before it arrives. Where it has spread elsewhere, it has caused severe tomato losses. Early photos from the people who handle tomatoes every day give counties the earliest possible signal.

Pairing the two keeps reporters practiced and ready, so the network is already running when a first leafminer find matters most.

## How it works

**Snap now, sort later.** Anyone who sees something that looks off texts one phone photo while they keep working. A reply comes back in English or Spanish with a one-tap link that records the location.

1. **Photo:** A reporter texts one or more photos of a leaf, fruit, or insect.
2. **First sort:** AI scores each photo against both target pests and their common lookalikes.
3. **Trained-people review:** Trained people review every possible match before anything moves forward.
4. **Official channels:** Counties and CDFA make every official call. Possible matches go to the county through its preferred protocol or the CDFA Pest Hotline. The county decides whether to collect a specimen and submits it to CDFA, and CDFA confirms any identification.

- **Reporting sites:** farms, vineyards, citrus groves, nurseries, farmers market sellers, grocery produce departments, restaurant kitchens, food banks and pantries, and community and home gardens
- **Lookalikes are part of the design**, so common insects and leaf damage are sorted out early
- **Pheromone traps and cameras are a second step**, placed at the highest-risk sites where photo evidence points
- **Every photo builds a shared library** of confirmed finds and lookalikes for each pest, and counties can add their own reference photos

The platform is designed so counties can add more pests over time.

## Tech stack

First Finds runs on the messaging, automation, and database stack Open Source Ag launched on September 15, 2026 for text-message microlearning. In December 2026 we began mirroring that stack for pest reporting, and AI image scoring is the new layer.

- **Twilio** receives texted photos and sends replies in English or Spanish, based on the language the reporter chooses in their first text
- **Make** carries each report from the incoming text to the database and runs the reply workflow
- **Airtable** stores every report as a record, with tables for Pests, Scores, Photos, county settings, and reference images
- **AI image scoring** rates each stored photo against a fixed rubric for both pests and their lookalikes. Scoring runs automatically, so reporters simply text and trained people review.
- **Location page** on FirstFindsCA.org reads the phone's location from a one-tap link in the reply, since texted photos arrive without location data
- **Reference uploads** come from counties through a simple form, adding photos to the shared library
- **Built to add pests** through shared rubric questions, labelled photos that can be rescored, reporter and upload permissions that cover future pests, and a written checklist for each new pest

## Roadmap

1. Photo capture proof of concept, with a one-button snap page as the leading design
2. Reporting database and lookalike guide for both pests
3. Trained-people review training and county practice runs
4. Reporting site recruitment and bilingual training materials, starting with three pilot sites
5. Reply workflow and open reporting summaries

## How we work

We test in real farm conditions and publish what works and what fails. See the [Open Source Ag profile](https://github.com/Open-Source-Ag).

## Get involved

Growers, vineyards, citrus growers, nurseries, produce buyers, and food banks can become reporting sites. Contact: Kelly@OpenSourceAgriculture.org

## License

Code: Mozilla Public License 2.0. Guides and photos: CC BY 4.0.
