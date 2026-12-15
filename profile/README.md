<a href="https://www.airasilicon.in/"><img width="100%" src="https://raw.githubusercontent.com/AiraSilicon/.github/main/profile/assets/airasilicon.jpg" alt="AiraSilicon — Semiconductor and Systems Engineering"></a>

<p align="center"><a href="https://www.airasilicon.in/capabilities"><strong>Engineering capabilities</strong></a> · <a href="https://www.airasilicon.in/insights"><strong>Technical guides</strong></a> · <a href="https://www.airasilicon.in/careers"><strong>Careers</strong></a> · <a href="https://www.airasilicon.in/contact"><strong>Contact us</strong></a></p>

Based in **Hyderabad, India**, AiraSilicon brings digital design, verification, firmware and lab engineers together to build and test semiconductor systems. We follow a design from the first RTL simulation through FPGA prototyping to the first boot on silicon.

## Run an engineering example

Each project includes a test suite. Clone the repository, open its directory and run `make test`. The examples use simulation or synthetic inputs, so you can try them without a board.

| Project | Question to investigate | Tools |
| --- | --- | --- |
| [RTL verification](https://github.com/AiraSilicon/rtl-verification) | Can a monitor catch a payload change on the acceptance edge? | Icarus Verilog, Python 3 |
| [FPGA prototyping](https://github.com/AiraSilicon/fpga-prototyping) | What happens when a new event arrives as firmware clears the previous one? | Icarus Verilog |
| [Embedded firmware](https://github.com/AiraSilicon/embedded-firmware) | Should the driver accept a sample on the last permitted poll? | C11 compiler |
| [Silicon validation](https://github.com/AiraSilicon/silicon-validation) | Does an earlier boot banner mean the system responds sooner? | Python 3.9+ |

## From a register write to a working system

Imagine a processor that can read a device ID, but never receives an interrupt after starting a transfer. Where would you look first?

<a href="https://www.airasilicon.in/rtl"><img width="49%" src="https://raw.githubusercontent.com/AiraSilicon/.github/main/profile/assets/chip-package-cover.jpg" alt="Illustration of the layers of a semiconductor package"></a> <a href="https://www.airasilicon.in/lab"><img width="49%" src="https://raw.githubusercontent.com/AiraSilicon/.github/main/profile/assets/board-bring-up.jpg" alt="Illustration of a packaged chip on a circuit board with copper traces"></a>

*Illustrative investigation. The artwork depicts generic hardware.*

| Engineering area | What to check | Evidence to share |
| --- | --- | --- |
| [RTL design and verification](https://www.airasilicon.in/rtl) | Did the controller accept the write after reset? | A waveform showing the write, register update and interrupt enable |
| [FPGA prototyping](https://www.airasilicon.in/fpga) | Does the prototype preserve the interrupt path to the processor? | An on-chip capture aligned with the simulation |
| [Embedded firmware](https://www.airasilicon.in/firmware) | Did the driver clear a pending event before the handler saw it? | A timestamped trace of register accesses and handler entry |
| [Post-silicon validation](https://www.airasilicon.in/lab) | Does the failure depend on how the board powers up? | Clock, power and reset measurements from passing and failing boots |

## Try a verification experiment

**How many words did the receiver accept?** In this synthetic trace, the sender holds valid high and presents the same value twice. The receiver stalls for two cycles.

<img width="100%" src="https://raw.githubusercontent.com/AiraSilicon/.github/main/profile/assets/handshake.png" alt="Valid stays high for edges 10 through 13. Ready is low on 10 and 11, then high on 12 and 13. Both accepted words are 0x35.">

The correct count is **two**. A monitor that records every valid edge counts four. A monitor that discards repeated values counts one. Both lose the relationship between the clock edge and the handshake.

[Open the Python model](https://github.com/AiraSilicon/.github/blob/main/examples/handshake.py) or run it locally with Python 3. It uses only the standard library.

```sh
git clone https://github.com/AiraSilicon/.github.git airasilicon-profile
python3 airasilicon-profile/examples/handshake.py
```

The output is `(256, 255, 247)`. Across all **256** eight-cycle ready patterns, sampling every valid edge disagrees with the reference in **255** cases. Dropping repeated accepted words fails in **247**. These counts describe this model and stimulus only.

[Walk through the experiment and its assumptions →](https://www.airasilicon.in/ready-valid-stalls)

## Engineering field guides

- [Planning an FPGA prototype](https://www.airasilicon.in/prototype-plan) — Decide which interfaces and timing behavior a driver test needs.
- [Reviewing verification coverage](https://www.airasilicon.in/coverage-review) — Connect an uncovered case to a requirement and choose the next test.
- [Keeping a board bring-up log](https://www.airasilicon.in/bring-up-log) — Record enough information for another engineer to repeat a failure.
- [Measuring boot time](https://www.airasilicon.in/boot-time-measurement) — Choose repeatable start and end events across hardware and software.

## Work with AiraSilicon

**Engineering projects** · [Compare engagement models](https://www.airasilicon.in/solutions) or [discuss a project](https://www.airasilicon.in/contact). A useful first message includes the platform, the symptom and the next milestone. Please keep confidential designs and customer information out of public issues.

**Engineering careers** · [View open roles](https://www.airasilicon.in/careers) and [explore life at AiraSilicon](https://www.airasilicon.in/life-at-airasilicon). When applying, describe a system you tested, the result you expected and what changed your understanding of the problem.

[www.airasilicon.in](https://www.airasilicon.in/) · [contact@airasilicon.in](mailto:contact@airasilicon.in)
