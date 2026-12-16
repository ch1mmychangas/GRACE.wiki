---
title: GRACE CS roadmap · parallel lanes, gates, and what to learn
config:
  theme: base
  themeVariables:
    fontSize: 14px
    lineColor: "#878787"
    edgeLabelBackground: "#FFFFFF"
    titleColor: "#1A1A1A"
  flowchart:
    curve: basis
    nodeSpacing: 28
    rankSpacing: 42
    wrappingWidth: 240
---

```mermaid
flowchart TD

%% Lxx = learning issue (GitHub sub-issue of that box). Learning for every box can start today;
%% arrows only show what building waits on. Amber = new or changed compared with v1.

    subgraph P1["Phase 1 · everything here can start now, in parallel"]
        T01["<b>T01 · GCS architecture</b><br/>Gesture vocabulary<br/><i>Learn: L01</i>"]
        T02["<b>T02 · GCS test criteria</b><br/>Define acceptable<br/><i>Learn: L02 · L03</i>"]
        T03["<b>T03 · Limelight → ESP32 link</b><br/>Interface contract<br/><i>Learn: L04</i>"]
        T04["<b>T04 · Limelight feasibility</b><br/>What can run on it?<br/><i>Learn: L05</i>"]
        T05["<b>T05 · Landmark model</b><br/>Train on x,y,z inputs<br/><i>Learn: L06 · L07 · L08</i>"]
        T06["<b>T06 · Optimize for 30 fps</b><br/>Measure, then shrink<br/><i>Learn: L09 · L10</i>"]
        T08["<b>T08 · Firmware architecture</b><br/>setup/loop diagram<br/><i>Learn: L12 · L13</i>"]
        T09["<b>T09 · C++ adapter pattern</b><br/>Hardware interfaces<br/><i>Learn: L14</i>"]
        T10["<b>T10 · I2C driver interface</b><br/>Sensor communication<br/><i>Learn: L15</i>"]
        T11["<b>T11 · PID research</b><br/>Docs only, start anytime<br/><i>Learn: L16 · L17</i>"]
        X01["<b>X01 · Test bench</b><br/>Hardware team (Trevor)<br/><i>Tracked as X01</i>"]
    end

    G1{{"<b>Gate 1</b><br/>firmware foundation done + bench ready"}}

    subgraph P2["Phase 2 · motor commands"]
        T12["<b>T12 · ToF anti-collision</b><br/>Halt on obstacle<br/><i>Learn: L18 · L19</i>"]
        T13["<b>T13 · Axis limits + motion</b><br/>Pot + limit switches<br/><i>Learn: L20 · L21 · L22</i>"]
        T14["<b>T14 · Smoothing + PID</b><br/>Closed-loop control<br/><i>Learn: L23</i>"]
    end

    G2{{"<b>Gate 2</b><br/>motor commands working"}}

    subgraph P3["Phase 3 · mapping + presets"]
        T07["<b>T07 · Gesture-to-motor map</b><br/>Model output to commands<br/><i>Learn: L11</i>"]
        T15["<b>T15 · Start-up preset</b><br/>Calibrate, default pose<br/><i>Learn: L24</i>"]
        T16["<b>T16 · Save + load presets</b><br/>STO / RCL, 3 slots<br/><i>Learn: L25</i>"]
        T17["<b>T17 · Preset menu + display</b><br/>Choose preset, show plane<br/><i>Learn: L26</i>"]
        T18["<b>T18 · Preset safety</b><br/>Halt, error, retry<br/><i>Learn: L27</i>"]
    end

    T19["<b>T19 · Integration + testing</b><br/>Gesture-to-motion pipeline vs GCS criteria<br/><i>Learn: L28</i>"]

    T01 --> T02
    T01 --> T05
    T04 -- "which runtime?" --> T06
    T05 --> T06
    T08 --> T09
    T09 --> T10
    T10 --> G1
    X01 --> G1
    G1 --> T12
    G1 --> T13
    T13 --> T14
    T11 -- "docs only" --> T14
    T12 --> G2
    T14 --> G2
    G2 --> T15
    T15 --> T16
    T16 --> T17
    T17 --> T18
    T06 --> T07
    T03 -- "message contract" --> T07
    G2 --> T07
    T07 --> T19
    T18 --> T19
    T02 -- "criteria" --> T19
    %% layout only: keep the Phase 1 lanes stacked and above Gate 1
    T02 ~~~ T03
    T04 ~~~ T05
    T11 ~~~ X01
    T03 ~~~ G1
    T06 ~~~ G1

    classDef ai fill:#EEEDFE,stroke:#534AB7,stroke-width:1px,color:#3C3489
    classDef aiNew fill:#EEEDFE,stroke:#BA7517,stroke-width:2.5px,color:#3C3489
    classDef fw fill:#E1F5EE,stroke:#0F6E56,stroke-width:1px,color:#085041
    classDef fwDocs fill:#E1F5EE,stroke:#0F6E56,stroke-width:1px,stroke-dasharray:5 4,color:#085041
    classDef ext fill:#EFEFEF,stroke:#5E5E5E,stroke-width:1px,stroke-dasharray:5 4,color:#444444
    classDef gate fill:#EFEFEF,stroke:#5E5E5E,stroke-width:1px,color:#333333
    class T01,T02,T05,T06,T07 ai
    class T03,T04 aiNew
    class T08,T09,T10,T12,T13,T14,T15,T16,T17,T18 fw
    class T11 fwDocs
    class X01 ext
    class T19,G1,G2 gate

    style P1 fill:#FBFBFB,stroke:#D6D6D6,color:#444444
    style P2 fill:#F6FCF9,stroke:#A9DCC8,color:#444444
    style P3 fill:#FBFBFB,stroke:#D6D6D6,color:#444444

    linkStyle default stroke:#878787,stroke-width:1.5px
    linkStyle 1,2,11,19 stroke:#BA7517,stroke-width:2.5px,color:#BA7517
    linkStyle 24,25,26,27,28 stroke:transparent,stroke-width:0px
```
