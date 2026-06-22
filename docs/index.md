---
icon: lucide/rocket
---

# Getting Started

Streamflow is a utility that will help the user keep a tidied and ready stream/channel collection in Dispatcharr. 

Even if its featureset is extensive, the main pipeline can be summed up in the following diagram.
</br></br>
![Automation Run Diagram](assets/automationrun.svg)

The main automation pipeline relies on 2 main building blocks:

- **Channels:** Groups of streams. A channel can contain multiple Automation Periods with a single Automation Profile attached to each.
- **Automation Period:** These periods are "events" that are triggered on a customized interval. This interval can be defined as a "each x minutes" rule or as a Cron rule. An automation profile assigned to a channel can contain one **Automation Profile**
- **Automation Profile:** These profiles define the effects that the user wants to be applied to a certain channel. A profile follows a configurable 3 step pipeline that is applied sequentially:
  - **Playlist Updating:** Makes Dispatcharr update the selected M3U sources.
  - **Stream Matching:** Matches and adds streams to the channel based on its TVG-ID/Regex rules.
  - **Stream Checking:** Performs a quality check via FFMpeg and orders the streams following user-defined parameters
  - **Channel Visibility:** Hides channels that match certain conditions.