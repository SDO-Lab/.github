<p align="right"><strong>English</strong> &nbsp;·&nbsp; <a href="https://github.com/SDO-Lab/.github/blob/main/profile/README.ru.md">Русский</a></p>

[![SDO Lab · Spiking Digital Organism](https://raw.githubusercontent.com/SDO-Lab/.github/main/profile/sdo-lab.webp)](https://lane.digital-spik-1411.chatgpt.site/)

<p align="center">
  <a href="https://lane.digital-spik-1411.chatgpt.site/#about"><strong>About the lab</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/GitMaxer/lane1beta#readme">Lane 1</a> &nbsp;·&nbsp;
  <a href="https://lane.digital-spik-1411.chatgpt.site/#architecture/answer">Architecture</a> &nbsp;·&nbsp;
  <a href="https://lane.digital-spik-1411.chatgpt.site/#partnership">Collaborate</a>
</p>

## Can a digital organism keep learning throughout its life?

**SDO Lab** is a nonprofit AI research lab studying recurrent spiking neural networks. Our goal is to build a digital organism that can learn from new experiences while retaining what it already knows.

We study how a network’s internal state shapes the words it generates. If its energy reserves change, will it give a different answer to the same question? Could that sensitivity help it adapt to unfamiliar situations and find creative solutions?

## [Lane 1](https://github.com/GitMaxer/lane1beta) · Beta

Lane 1 is the first model built on the Lane architecture. You can follow one of its responses, tick by tick, in a recorded experiment.

[![Lane 1 recorded 701 spikes over 34 ticks. Activity peaked at 110 spikes on tick 42. Open the recording at that tick.](https://raw.githubusercontent.com/SDO-Lab/.github/main/profile/trace.en.svg)](https://lane.digital-spik-1411.chatgpt.site/#lab/42)

At [tick 40](https://lane.digital-spik-1411.chatgpt.site/#lab/40), Lane 1 selected `electrical`. Neural activity peaked **two ticks later**, with 110 recorded spikes. The recording shows the timing. Testing whether the spike pattern caused a word choice requires a separate experiment.

<details>
<summary>Read the exact response and inspect the data</summary>

> **Prompt**　What do neurons transmit?
>
> **Lane 1**　`electrical... electrical..`

This compact CPU run used four columns of 128 neurons and seed 42. We trained the model on one question–answer pair and repeated the same question. The repetition and punctuation above are verbatim. This run does not test generalization.

Each bar counts entries in the `spikes` array of a `type=tick` record. The `active` field identifies the observed columns. The trace spans ticks 35–68 and ends with `final.reason = learned_eos`. The token sequence and response come from `choice.piece` and `final.text`.

[Raw trace](https://lane.digital-spik-1411.chatgpt.site/lane-1-4x128.jsonl) · [Recording setup](https://lane.digital-spik-1411.chatgpt.site/capture.txt) · [Source revision](https://github.com/GitMaxer/lane1beta/commit/1a055539cb67f38c68f983d349c4dc9464847e33)

</details>

## Work with us

Can you design a test that separates memory from generalization, reproduce a result, or make neural activity easier to explore? We welcome collaborators in neuroscience, machine learning, engineering and design.

**[Propose a collaboration →](https://lane.digital-spik-1411.chatgpt.site/#partnership)** &nbsp; · &nbsp; [Contact the lab](https://lane.digital-spik-1411.chatgpt.site/#contact) &nbsp; · &nbsp; [Report an issue](https://github.com/GitMaxer/lane1beta/issues)
