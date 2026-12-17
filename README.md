# Xinzhi (Berry) Liu

[![Website](https://img.shields.io/badge/Website-xinzhiliuberry.github.io-1f5a8c?style=flat-square&logo=githubpages&logoColor=white)](https://xinzhiliuberry.github.io/)
[![Google Scholar](https://img.shields.io/badge/Google%20Scholar-profile-4285F4?style=flat-square&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=cK_XQhAAAAAJ)
[![ORCID](https://img.shields.io/badge/ORCID-0000--0002--8032--0965-A6CE39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0000-0002-8032-0965)
[![Web of Science](https://img.shields.io/badge/Web%20of%20Science-JXM--0722--2024-5E33BF?style=flat-square&logo=clarivate&logoColor=white)](https://www.webofscience.com/wos/author/record/JXM-0722-2024)
[![Scopus](https://img.shields.io/badge/Scopus-58737537000-E9711C?style=flat-square&logo=elsevier&logoColor=white)](https://www.scopus.com/authid/detail.uri?authorId=58737537000)
[![Warwick](https://img.shields.io/badge/Warwick-profile-5B3069?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0naHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmcnIHZpZXdCb3g9JzAgMCAyNCAyNCcgZmlsbD0nd2hpdGUnPjxwYXRoIGQ9J00xMiAyIDIgN3YyaDIwVjd6Jy8%2BPHBhdGggZD0nTTQgMTBoMi41djhINHpNOC41IDEwSDExdjhIOC41ek0xMyAxMGgyLjV2OEgxM3pNMTcuNSAxMEgyMHY4aC0yLjV6TTIgMTloMjB2M0gyeicvPjwvc3ZnPg%3D%3D)](https://profiles.warwick.ac.uk/u2471719-xinzhi-liu)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-xinzhi--liu-0A66C2?style=flat-square)](https://www.linkedin.com/in/xinzhi-liu-585a4b17b/)

Power electronics engineer working on GaN and SiC device reliability at circuit level. I build the test hardware, gate drivers and measurement workflows that show how wide bandgap devices behave, degrade and fail under real converter conditions, and use SPICE and TCAD to explain what the measurements show.

Postdoctoral Research Fellow, [PERC Lab](https://warwick.ac.uk/fac/sci/eng/engresearch/electricalpowerandcontrol/electrothermalcharacterisationandreliabilitylab/), School of Engineering, University of Warwick, UK.

Full profile, CV and publication list: **[xinzhiliuberry.github.io](https://xinzhiliuberry.github.io/)**

### Current work

- **650 V dual-gate GaN bidirectional switches:** short-circuit, UIS and surge robustness, using a multi-board adapter with dual isolated, Kelvin-referenced gate drivers
- **Current collapse under stress history:** an isolated stress-dwell technique that sets off-state stress, dwell time and current pulse independently (IEEE TDMR, 2026)
- **Repetitive ZVS pulse platform:** repeated current pulses without off-state voltage stress, with selectable gate states

### What I work on

- **Converter-level test platforms:** third-quadrant reverse conduction, dynamic R<sub>DS(on)</sub> and current collapse, multi-pulse C<sub>oss</sub> extraction, short circuit, UIS, surge and linear-mode testing
- **Devices:** single and dual gate bidirectional GaN switches, Schottky p-GaN HEMTs, GITs, SiC MOSFETs, GaN/IGBT and SiC/IGBT hybrid switches (40 V to 1200 V)
- **Hardware:** Altium PCB design, isolated Kelvin-referenced gate drivers, low-inductance power loops, STM32 pulse timing firmware
- **Modelling:** LTspice electro-thermal models, Sentaurus TCAD
- **Data:** Python and PowerShell for instrument control and large waveform datasets

### Selected publications

- **X. Liu** et al., "A Stress-Dwell Technique for Current-Collapse Evaluation in Bidirectional Normally-Off p-GaN HEMTs," *IEEE Transactions on Device and Materials Reliability*, 2026. [doi:10.1109/TDMR.2026.3751157](https://doi.org/10.1109/TDMR.2026.3751157)
- **X. Liu** et al., "Output Capacitance Extraction of p-GaN HEMTs Under Multi Pulse Switching Across Variable Frequencies and Drain-Bias Stress," *IEEE Transactions on Power Electronics*, 2026. [doi:10.1109/TPEL.2026.3651976](https://doi.org/10.1109/TPEL.2026.3651976)
- **X. Liu** et al., "Evaluation of Third Quadrant Dynamic On-resistance and Thermal Impedance of GaN e-HEMTs using Converter Level Switching Tests," *ECCE Europe*, 2026. [doi:10.1109/ECCEEUROPE67962.2026.11737951](https://doi.org/10.1109/ECCEEUROPE67962.2026.11737951)
- O. Alatise, H. Ayala, **X. Liu** et al., "Integrated Robustness Test Systems of Wide Bandgap Power Devices," *IEEE Journal of Emerging and Selected Topics in Power Electronics*, 2026. [doi:10.1109/JESTPE.2026.3751357](https://doi.org/10.1109/JESTPE.2026.3751357)

28 peer-reviewed papers in total. Full list on [Google Scholar](https://scholar.google.com/citations?user=cK_XQhAAAAAJ) and [ORCID](https://orcid.org/0000-0002-8032-0965).

### Code

- [ltspice-data-reducer](https://github.com/XinzhiLiuBerry/ltspice-data-reducer): shrink large LTspice transient exports while keeping signal peaks
