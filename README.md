[![Shivansh Bagri, Co-founder of Khetvaani Technologies. A sound wave runs through fields of wheat at sunrise.](assets/fields.webp)](https://www.khetvaani.in/)

# Shivansh Bagri

**Co-founder of [Khetvaani Technologies](https://www.khetvaani.in/founders/shivansh-bagri/) · M.Tech in VLSI Design at NIT Hamirpur · GATE 2026 qualified**

I design digital circuits and build software for farmers. At Khetvaani, I lead technology and product development across the field rover, sensors, multilingual AI and farmer app.

[LinkedIn](https://www.linkedin.com/in/shivansh-bagri-788172256/) · [Contact](mailto:ceo@khetvaani.in) · [VLSI Design Lab](https://github.com/shivanshbagri/vlsi-design-lab) · [Academic projects](https://github.com/shivanshbagri/vlsi-design-lab/blob/main/docs/projects.md)

## Featured engineering work

| Project | Try it | Live checks |
| --- | --- | --- |
| [Khetvaani](https://github.com/shivanshbagri/khetvaani) · JavaScript | [Compare two plots in four languages](https://github.com/shivanshbagri/khetvaani#try-a-field-comparison) · [Read the tests](https://github.com/shivanshbagri/khetvaani/blob/main/tests/field-note.test.mjs) | [![Field note tests](https://github.com/shivanshbagri/khetvaani/actions/workflows/field-note.yml/badge.svg)](https://github.com/shivanshbagri/khetvaani/actions/workflows/field-note.yml) |
| [VLSI Design Lab](https://github.com/shivanshbagri/vlsi-design-lab) · SystemVerilog | [Run the simulations](https://github.com/shivanshbagri/vlsi-design-lab#run-the-simulations) · [Inspect a FIFO stall](https://github.com/shivanshbagri/vlsi-design-lab#what-happens-when-the-reader-stops) | [![RTL verification](https://github.com/shivanshbagri/vlsi-design-lab/actions/workflows/rtl.yml/badge.svg)](https://github.com/shivanshbagri/vlsi-design-lab/actions/workflows/rtl.yml) |

## Khetvaani Technologies

**[khetvaani.in](https://www.khetvaani.in/)** · **[90-second presentation](https://www.khetvaani.in/#journey)** · **[हिंदी में देखें](https://www.khetvaani.in/hi/#journey)** · [Ideation and tech stack](https://github.com/shivanshbagri/khetvaani/blob/main/docs/ideation.md)

### Field Rover · Concept animations

[Soil sampling and seed placement](https://github.com/shivanshbagri/khetvaani/tree/main/demo/rover) · [Bilingual field walkthrough](https://github.com/shivanshbagri/khetvaani/blob/main/docs/tomato.md)

The two clips show how the probe and seed gripper would move. The offline demo includes English and Hindi descriptions, with playback controls for each step.

### OURROS AI · Online test

[Open in browser](https://ourras-ai.sani-bagri-1052.chatgpt.site/chat) · [Android APK and installation](https://www.khetvaani.in/ourros-ai/) · [हिंदी गाइड](https://github.com/shivanshbagri/khetvaani/blob/main/docs/ourros-hi.md)

Ask a farming question by voice or text and add a crop photo if helpful. The test app needs internet and location access. It sends your question, recent chat context, location and selected photo to an online service. Please leave out personal details.

<details>
<summary><strong>Why we started and how the field rover would work</strong></summary>


In conversations with local farmers, one problem kept coming up. Walking every row takes time, and soil near the path can look quite different from soil at the far end of the same field. [Soham Kanaujia](https://www.khetvaani.in/founders/soham-kanaujia/) and I started Khetvaani to help growers decide **where to check first**.

1. **Soil testing.** Compare several locations and flag differences for a closer look. Nutrient levels and impurities each need their own tests. In our [field note demo](https://github.com/shivanshbagri/khetvaani#try-a-field-comparison), two sample readings differ by 25 points. A farmer can record what they find in their own words.
2. **Farm robotics.** Our [Field Rover concept](https://www.khetvaani.in/#rover) shows how a farmer could approve a route on a phone, inspect the soil and plan seed placement. We’re exploring shared equipment to keep costs down.
3. **Selling a harvest.** The [marketplace example](https://www.khetvaani.in/#market) shows how two growers with 300 kg and 200 kg of tomatoes could fill one 500 kg order together.

</details>

### OURRAS AI · An offline prototype

> **हमार धान के पत्ता पियर हो गइल बा।**  
> The leaves on my rice plants are turning yellow.

Which leaves changed first? Are a few plants affected, or the whole field? OURRAS asks follow-up questions so the grower can prepare a clearer note for a local expert.

<details>
<summary><strong>How I test the same observation in four languages</strong></summary>

| Language | Example input |
| --- | --- |
| Bhojpuri | हमार धान के पत्ता पियर हो गइल बा |
| Hindi | धान की पत्तियाँ पीली पड़ रही हैं। |
| Hinglish | Dhaan ke patte peele ho rahe hain |
| English | The leaves on my rice plants are turning yellow. |

All four examples reach the crop symptoms topic in the offline prototype. I check the topic and reply language separately. A field expert still needs to assess the cause.

[Share an example on GitHub](https://github.com/shivanshbagri/shivanshbagri/issues/new?title=Local%20wording%20for%20yellow%20rice%20leaves&body=Language%20or%20dialect%3A%20%0AHow%20I%20would%20say%20it%3A%20)

</details>

**Stack** · Python and scikit-learn for training, JavaScript for offline classification across 12 topics, and an optional local Qwen model through Ollama. The [standalone field note demo](https://github.com/shivanshbagri/khetvaani/raw/refs/heads/main/demo/field-note.html) uses HTML, CSS and JavaScript with sample data. Download it and open it in a browser.

## VLSI and embedded systems

[![Verilog and RTL](assets/rtl.svg)](https://github.com/shivanshbagri/vlsi-design-lab/tree/main/rtl) [![FPGA and Vivado](assets/fpga.svg)](https://github.com/shivanshbagri/vlsi-design-lab) [![Sentaurus TCAD](assets/tcad.svg)](https://github.com/shivanshbagri/vlsi-design-lab/blob/main/docs/projects.md#finfet-simulation) [![Embedded C](assets/embedded.svg)](https://github.com/shivanshbagri/vlsi-design-lab/blob/main/docs/projects.md#voice-controlled-robot) [![Python and JavaScript](assets/software.svg)](https://github.com/shivanshbagri/khetvaani/blob/main/docs/ideation.md#technology-stack)

I’ve worked on Verilog RTL, FPGA implementation, static timing analysis, CMOS layout and firmware for 8051, PIC and ARM microcontrollers. I’m open to entry-level VLSI and embedded systems roles.

### [VLSI Design Lab](https://github.com/shivanshbagri/vlsi-design-lab)

Two AI-assisted SystemVerilog lab exercises explore how to average a stream of sensor readings. Run `make test` to reproduce the checks.

| Design | What the simulation verified |
| --- | --- |
| [RISC-V sensor core](https://github.com/shivanshbagri/vlsi-design-lab/blob/main/rtl/rv32_sensor.sv) | A small RV32I subset program read four samples and stored the integer mean of 550. |
| [Streaming average and FIFO](https://github.com/shivanshbagri/vlsi-design-lab/blob/main/rtl/field_queue.sv) | The testbench checked 768 outputs with zero mismatches, including stalls and simultaneous reads and writes. |

[View waveform](https://github.com/shivanshbagri/vlsi-design-lab#what-happens-when-the-reader-stops) · [Testbenches](https://github.com/shivanshbagri/vlsi-design-lab/tree/main/sim) · [Lint and synthesis results](https://github.com/shivanshbagri/vlsi-design-lab/blob/main/docs/verification.md#tool-results)

### Academic work

| Area | Project notes |
| --- | --- |
| CMOS and device simulation | [Inverter, NAND and NOR layouts](https://github.com/shivanshbagri/vlsi-design-lab/blob/main/docs/projects.md#cmos-gate-design-and-layout) · [FinFET](https://github.com/shivanshbagri/vlsi-design-lab/blob/main/docs/projects.md#finfet-simulation) · [Gate-all-around FET](https://github.com/shivanshbagri/vlsi-design-lab/blob/main/docs/projects.md#gate-all-around-fet-simulation) |
| Electronics and embedded systems | [Piezoelectric energy harvesting](https://github.com/shivanshbagri/vlsi-design-lab/blob/main/docs/projects.md#piezoelectric-energy-harvesting) · [Voice-controlled robot](https://github.com/shivanshbagri/vlsi-design-lab/blob/main/docs/projects.md#voice-controlled-robot) · [Smart mirror](https://github.com/shivanshbagri/vlsi-design-lab/blob/main/docs/projects.md#smart-mirror) |

[All repositories](https://github.com/shivanshbagri?tab=repositories) · [Contribution history](https://github.com/shivanshbagri?tab=overview#js-contribution-activity) · [Khetvaani founders](https://www.khetvaani.in/founders/)
