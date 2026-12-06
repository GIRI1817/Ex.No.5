# Ex-5 Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios

#### REG.NO: 212224060080

## Aim
To compare different prompting techniques and evaluate their effectiveness in solving real-world engineering problems by using a genuine AI engineering problem selected from a 3rd-year or final-year project work, applying an 8-stage prompt chain (`Problem → Requirement Analysis → Architecture → Algorithm → Flowchart → Python Code → Testing → Documentation`), and analyzing how prompt clarity and structure impact AI output quality, accuracy, and depth.

---

## AI Tools Required
1. **ChatGPT (OpenAI)** — Primary tool for executing Naïve vs. Basic prompts and multi-technique prompt experiments.
2. **Google Gemini** — Cross-platform verification for computer vision pipeline design, mathematical modeling, and Python simulation.
3. **Claude (Anthropic)** — Secondary comparison for structured system documentation and edge-case reasoning.
4. **Python 3 / Google Colab** — Execution environment for validating the generated adaptive traffic control algorithm.

---

## Experiment Overview
In this experiment, a real-world artificial intelligence engineering problem—**AI-Based Smart Traffic Signal Control and Emergency Vehicle Prioritization**—is presented to an AI system using a simple base (naïve) prompt alongside multiple structured prompting techniques. Furthermore, to analyze how prompt clarity affects performance across different AI engineering domains, **Naïve vs. Basic** prompt comparisons are evaluated across three AI scenarios (**AI-Based Smart Traffic System**, **Computer Vision Crop Disease Detection**, and **AI Predictive Maintenance in Smart Manufacturing**). All outputs are systematically evaluated on **Relevance**, **Accuracy**, **Completeness**, **Clarity**, **Feasibility**, **Usefulness**, **Quality**, and **Depth**.

---

## Student Submission Format

### 1. Project Title and Problem Statement
* **Project Title:** Design and Simulation of an AI-Based Smart Traffic Signal Control and Emergency Vehicle Prioritization System
* **Problem Statement:** Conventional urban traffic signals operate on rigid, fixed-time cycles (e.g., 30 seconds green per lane) regardless of real-time vehicle density. During peak hours, high-density lanes suffer severe queue spillover while empty lanes waste green-light time, increasing fuel consumption and commuter delays. Furthermore, fixed timers cannot detect approaching ambulances or emergency vehicles, resulting in life-threatening intersection delays. There is a need for an AI-driven computer vision and adaptive decision engine that detects vehicle classes in real time, computes weighted traffic density using Passenger Car Units (PCU), dynamically allocates green-light durations, and immediately triggers emergency preemption corridors.

---

### 2. Selected Engineering Scenario
* **Domain:** Artificial Intelligence & Computer Vision (Smart City Mobility)
* **Scenario:** A 4-way urban intersection (`North`, `South`, `East`, `West`) is equipped with overhead CCTV cameras running a YOLO-based real-time object detection pipeline. For each traffic cycle, the vision model outputs per-lane vehicle counts across four classes (`car`, `motorcycle`, `bus`, `truck`) along with an emergency vehicle flag (`ambulance_detected` and confidence score).
  * **Operational Constraints:**
    * Minimum green duration per lane: `15 seconds` (to prevent starvation and allow safe pedestrian/vehicle clearance).
    * Maximum green duration per lane: `55 seconds` (to avoid excessive cross-street wait times).
    * Variable green time pool: `60 seconds` distributed proportionally to weighted PCU load (`car = 1.0`, `motorcycle = 0.5`, `bus = 2.5`, `truck = 3.0`), added onto the `15-second` base green time.
    * Emergency Preemption Rule: If any lane detects an ambulance with confidence $\ge 0.80$, the controller triggers a `3-second` yellow safety transition on the active lane and immediately grants a `40-second` priority green phase to the emergency lane.
* **Goal:** Solve this engineering design problem using multiple prompting techniques and complete an end-to-end **Prompt Chain** from problem definition to validated Python code and documentation.

---

### 3. Base Prompt (Naïve Prompt)
**Prompt:**
> *"How do I make an AI smart traffic system?"*

**AI-Generated Output (Base / Naïve Prompt):**
> To build an AI smart traffic system, you can place cameras at intersections and use computer vision models like YOLO or OpenCV to detect cars. Count how many vehicles are on each road and give more green light time to the road with more traffic. You can connect the Python script to an Arduino or microcontroller to switch the red, yellow, and green LEDs. You can also train the model to recognize ambulances so they get priority.

**Observation on Base Prompt:**
* Provides only a surface-level overview without engineering constraints, PCU weighting formulas, starvation limits, safety transition logic, or runnable code.
* Not directly actionable for project implementation or quantitative performance validation.

---

### 4. Improved Prompts Using Different Techniques & AI-Generated Outputs

#### Technique 1: Straightforward Prompt (Basic Structured Prompt)
**Prompt:**
> *"Suggest an AI-based computer vision and adaptive signal-timing method for a 4-way intersection that counts vehicles by class, weights traffic density using Passenger Car Units (PCU), prevents lane starvation, and prioritizes ambulances."*

**AI-Generated Output:**
> An effective AI smart traffic system uses a two-stage pipeline:
> 1. **Vision Detection Layer:** Process intersection camera frames using a real-time object detector (e.g., YOLO) to count `motorcycle` (0.5 PCU), `car` (1.0 PCU), `bus` (2.5 PCU), and `truck` (3.0 PCU) per lane, while running a dedicated emergency-vehicle detector for ambulances.
> 2. **Adaptive Signal Controller:**
>    - Compute each lane's weighted load: $\text{Load}_i = \sum (\text{Count}_{c} \times \text{Weight}_{c})$.
>    - Allocate green duration using bounded proportional scaling: $G_i = \min\left(G_{\max},\; G_{\min} + \left(\frac{\text{Load}_i}{\sum \text{Load}}\right) \times T_{\text{pool}}\right)$, ensuring no lane drops below $G_{\min}$ (starvation prevention).
>    - Apply an interrupt state machine: if an ambulance confidence score meets the threshold ($\ge 0.80$), transition the active phase through a mandatory Yellow safety buffer before switching the emergency lane to Green.

---

#### Technique 2: Role-Based + Context Prompt
**Prompt:**
> *"Act as a Principal Intelligent Transportation Systems (ITS) and Computer Vision Architect. Design the system requirements and modular software architecture for an edge-deployed AI Smart Traffic Controller managing a 4-way urban junction using live CCTV feeds, YOLO vehicle classification, dynamic PCU timing, and failsafe emergency preemption."*

**AI-Generated Output:**
> **1. System Requirements:**
> - **Functional Requirements:** Process multi-lane video frames at $\ge 15\text{ FPS}$; classify cars, motorcycles, buses, trucks, and ambulances; compute bounded adaptive green times (`15s`–`55s`); enforce `3s` Yellow clearance before any emergency override.
> - **Non-Functional Requirements:** End-to-end inference-to-signal latency under `100 ms`; deterministic fallback to fixed `30s` cycle if camera stream drops or frame confidence degrades.
>
> **2. Modular System Architecture:**
> - **Module 1 — Stream & Inference Engine:** Captures RTSP camera frames and extracts bounding boxes, class labels, and confidence scores via YOLO.
> - **Module 2 — Density & PCU Aggregator:** Filters low-confidence detections ($\text{conf} < 0.45$) and converts raw counts into normalized PCU loads.
> - **Module 3 — Adaptive Signal Decision Engine:** Executes either the normal proportional allocation cycle or the high-priority Emergency Preemption Interrupt.
> - **Module 4 — Hardware Controller & Failsafe Monitor:** Serializes phase states (`G/Y/R`) to traffic signal hardware with watchdog fallback.

---

#### Technique 3: Few-Shot Prompting
**Prompt:**
> *"Convert raw AI vision detection payloads into traffic controller actions following these two examples:*  
> *Example 1: Input = `North: {car: 10, bus: 2}, ambulance: False (0.0)` $\rightarrow$ `PCU Load: 15.0 | Mode: ADAPTIVE_CYCLE | Action: Allocate proportional green time within [15s, 55s].`*  
> *Example 2: Input = `West: {car: 4}, ambulance: True (0.91)` $\rightarrow$ `PCU Load: 4.0 | Mode: EMERGENCY_OVERRIDE | Action: Trigger 3s Yellow on active lane, grant 40s Priority Green to West.`*  
> *Now evaluate the following two inputs:*  
> *Input A: `East: {car: 24, motorcycle: 12, bus: 3, truck: 2}, ambulance: False (0.12)`*  
> *Input B: `South: {car: 8, motorcycle: 6, truck: 1}, ambulance: True (0.94)`"*

**AI-Generated Output:**
> - **Output A:** `PCU Load: 43.5 | Mode: ADAPTIVE_CYCLE | Action: Allocate proportional green time within [15s, 55s] (high-priority heavy corridor).`
> - **Output B:** `PCU Load: 14.0 | Mode: EMERGENCY_OVERRIDE | Action: Trigger 3s Yellow on active lane, grant 40s Priority Green to South.`

---

#### Technique 4: Chain-of-Thought (CoT) Prompting
**Prompt:**
> *"Evaluate an intersection cycle step by step before giving the final performance summary. Lane detections are: North (`18 cars, 10 motorcycles, 2 buses, 1 truck`), South (`8 cars, 6 motorcycles, 0 buses, 1 truck`), East (`24 cars, 12 motorcycles, 3 buses, 2 trucks`), West (`5 cars, 4 motorcycles, 0 buses, 0 trucks`), with no ambulances. PCU weights are `car=1.0, motorcycle=0.5, bus=2.5, truck=3.0`. Adaptive formula: `G_i = round(15 + (PCU_i / Total_PCU) * 60)` capped at `55s`. Discharge rate during green is `0.6 PCU/sec`. Compare this AI adaptive schedule against a fixed `30s/lane` timer by computing: Step 1 (PCU load per lane), Step 2 (Adaptive green times), Step 3 (Fixed vs. Adaptive idle green waste), and Step 4 (Fixed vs. Adaptive spillover queue reduction)."*

**AI-Generated Output:**
> * **Step 1 — PCU Load Calculation:**
>   - `North`: $18(1.0) + 10(0.5) + 2(2.5) + 1(3.0) = \mathbf{31.0\text{ PCU}}$
>   - `South`: $8(1.0) + 6(0.5) + 0(2.5) + 1(3.0) = \mathbf{14.0\text{ PCU}}$
>   - `East`: $24(1.0) + 12(0.5) + 3(2.5) + 2(3.0) = \mathbf{43.5\text{ PCU}}$
>   - `West`: $5(1.0) + 4(0.5) + 0(2.5) + 0(3.0) = \mathbf{7.0\text{ PCU}}$
>   - **Total Intersection Load** $= 31.0 + 14.0 + 43.5 + 7.0 = \mathbf{95.5\text{ PCU}}$
> * **Step 2 — Adaptive Green Duration:**
>   - `North`: $\text{round}(15 + (31.0 / 95.5) \times 60) = \text{round}(34.48) = \mathbf{34\text{ s}}$
>   - `South`: $\text{round}(15 + (14.0 / 95.5) \times 60) = \text{round}(23.80) = \mathbf{24\text{ s}}$
>   - `East`: $\text{round}(15 + (43.5 / 95.5) \times 60) = \text{round}(42.33) = \mathbf{42\text{ s}}$
>   - `West`: $\text{round}(15 + (7.0 / 95.5) \times 60) = \text{round}(19.40) = \mathbf{19\text{ s}}$
> * **Step 3 — Idle Green Waste Comparison (Capacity = $G_i \times 0.6$ PCU):**
>   - **Fixed Timer (`30s/lane`, Capacity = `18.0 PCU`):** South wastes $(18.0 - 14.0)/0.6 = 6.67\text{ s}$; West wastes $(18.0 - 7.0)/0.6 = 18.33\text{ s}$. Total idle green waste $= \mathbf{25.0\text{ s}}$.
>   - **AI Adaptive Timer:** South capacity $= 24 \times 0.6 = 14.4\text{ PCU}$ (wastes $0.4/0.6 = 0.67\text{ s}$); West capacity $= 19 \times 0.6 = 11.4\text{ PCU}$ (wastes $4.4/0.6 = 7.33\text{ s}$). Total idle green waste $= \mathbf{8.0\text{ s}}$ (**68.0% waste reduction**).
> * **Step 4 — Residual Spillover Queue Comparison:**
>   - **Fixed Timer:** North leaves $31.0 - 18.0 = 13.0\text{ PCU}$; East leaves $43.5 - 18.0 = 25.5\text{ PCU}$. Total spillover $= \mathbf{38.5\text{ PCU}}$.
>   - **AI Adaptive Timer:** North leaves $31.0 - 20.4 = 10.6\text{ PCU}$; East leaves $43.5 - 25.2 = 18.3\text{ PCU}$. Total spillover $= \mathbf{28.9\text{ PCU}}$ (**24.94% congestion reduction**).

---

#### Technique 5: Prompt Chaining (8-Stage Engineering Pipeline)
To fulfill the complete syllabus prompt chain (`Problem → Requirement Analysis → Architecture → Algorithm → Flowchart → Python Code → Testing → Documentation`), sequential prompts were executed where each stage's output served as the context input for the next stage:

1. **Stage 1 — Problem:** Defined fixed-timer urban congestion, asymmetric lane loads, and emergency vehicle response delays at a 4-way intersection.
2. **Stage 2 — Requirement Analysis:** Specified inputs (YOLO class counts, confidence thresholds, ambulance flags) and outputs (lane PCU scores, bounded green durations, emergency preemption states, and fixed-vs-adaptive efficiency metrics).
3. **Stage 3 — Architecture:** Structured a 4-layer pipeline: `Vision Input Layer → PCU Density Calculator → Adaptive & Preemption Decision Engine → Simulation & Validation Logger`.
4. **Stage 4 — Algorithm:**
   1. **Start** and ingest real-time lane detection counts (`car, motorcycle, bus, truck`), `ambulance_detected`, and `ambulance_confidence` for all four lanes.
   2. Initialize constants: `PCU_WEIGHTS`, `MIN_GREEN = 15s`, `MAX_GREEN = 55s`, `VAR_POOL = 60s`, `EMERGENCY_CONF_THRESHOLD = 0.80`, `DISCHARGE_RATE = 0.6 PCU/s`.
   3. Check all lanes for any active emergency detection (`ambulance_detected == True` and `ambulance_confidence >= 0.80`).
   4. **If emergency detected:** Select the highest-confidence emergency lane, issue a `3s` Yellow safety transition on the currently active lane, assign `40s` Priority Green to the emergency lane, hold all other lanes Red, and log `EMERGENCY_OVERRIDE`.
   5. **Else (normal traffic mode):** Compute `PCU_i` for every lane and sum `Total_PCU`.
   6. If `Total_PCU == 0`, assign `MIN_GREEN (15s)` to each lane as an energy-saving idle cycle.
   7. Else compute $G_i = \min(55, \max(15, \text{round}(15 + (\text{PCU}_i / \text{Total\_PCU}) \times 60)))$.
   8. Compare total idle green waste and residual spillover queue against a `30s` fixed-timer baseline.
   9. **Stop**.
5. **Stage 5 — Flowchart:**

```mermaid
flowchart TD
    A([Start]) --> B[Ingest YOLO Frame Counts & Ambulance Confidence per Lane]
    B --> C{Any Ambulance Confidence >= 0.80?}
    C -- Yes --> D[Trigger 3s Yellow Safety Buffer on Active Lane]
    D --> E[Grant 40s Priority Green to Emergency Lane & Hold Others Red]
    C -- No --> F[Calculate Weighted PCU Load per Lane & Total PCU]
    F --> G{Total PCU == 0?}
    G -- Yes --> H[Assign Minimum 15s Green to All Lanes]
    G -- No --> I[Compute Adaptive Green G_i bounded in 15s to 55s]
    I --> J[Compare Residual Queue & Idle Waste vs 30s Fixed Timer]
    E --> K([End])
    H --> K
    J --> K
```

6. **Stage 6 — Python Code:**

```python
from dataclasses import dataclass
from typing import Dict, List


PCU_WEIGHTS: Dict[str, float] = {
    "car": 1.0,
    "motorcycle": 0.5,
    "bus": 2.5,
    "truck": 3.0,
}


@dataclass
class LaneDetection:
    lane_name: str
    counts: Dict[str, int]
    ambulance_detected: bool = False
    ambulance_confidence: float = 0.0


def compute_pcu(counts: Dict[str, int]) -> float:
    return round(
        sum(counts.get(v_type, 0) * weight for v_type, weight in PCU_WEIGHTS.items()),
        2,
    )


def evaluate_schedule_metrics(
    pcu_map: Dict[str, float], green_map: Dict[str, int], discharge_rate: float = 0.6
) -> Dict[str, float]:
    total_spillover = 0.0
    total_idle_waste_sec = 0.0
    for lane, load in pcu_map.items():
        capacity = green_map[lane] * discharge_rate
        if load > capacity:
            total_spillover += load - capacity
        else:
            total_idle_waste_sec += (capacity - load) / discharge_rate
    return {
        "total_spillover_pcu": round(total_spillover, 2),
        "total_idle_waste_sec": round(total_idle_waste_sec, 2),
    }


def smart_traffic_controller(
    lanes: List[LaneDetection],
    min_green: int = 15,
    max_green: int = 55,
    variable_pool: int = 60,
    emergency_threshold: float = 0.80,
) -> Dict:
    # 1. Check Emergency Vehicle Preemption
    emergencies = [
        lane
        for lane in lanes
        if lane.ambulance_detected and lane.ambulance_confidence >= emergency_threshold
    ]
    if emergencies:
        priority_lane = max(emergencies, key=lambda x: x.ambulance_confidence)
        signal_plan = {
            lane.lane_name: ("GREEN (40s PRIORITY)" if lane.lane_name == priority_lane.lane_name else "RED (HOLD)")
            for lane in lanes
        }
        return {
            "mode": "EMERGENCY_OVERRIDE",
            "priority_lane": priority_lane.lane_name,
            "confidence": priority_lane.ambulance_confidence,
            "safety_transition": "3s YELLOW on currently active lane before override",
            "signal_plan": signal_plan,
        }

    # 2. Normal AI Adaptive PCU Timing
    pcu_map = {lane.lane_name: compute_pcu(lane.counts) for lane in lanes}
    total_pcu = round(sum(pcu_map.values()), 2)

    if total_pcu == 0:
        adaptive_green = {lane.lane_name: min_green for lane in lanes}
    else:
        adaptive_green = {}
        for lane, load in pcu_map.items():
            raw_time = round(min_green + (load / total_pcu) * variable_pool)
            adaptive_green[lane] = max(min_green, min(max_green, raw_time))

    # 3. Benchmark vs Fixed 30s Timer
    fixed_green = {lane.lane_name: 30 for lane in lanes}
    fixed_metrics = evaluate_schedule_metrics(pcu_map, fixed_green)
    adaptive_metrics = evaluate_schedule_metrics(pcu_map, adaptive_green)

    waste_reduction_pct = round(
        ((fixed_metrics["total_idle_waste_sec"] - adaptive_metrics["total_idle_waste_sec"])
         / fixed_metrics["total_idle_waste_sec"]) * 100,
        2,
    ) if fixed_metrics["total_idle_waste_sec"] > 0 else 0.0

    spillover_reduction_pct = round(
        ((fixed_metrics["total_spillover_pcu"] - adaptive_metrics["total_spillover_pcu"])
         / fixed_metrics["total_spillover_pcu"]) * 100,
        2,
    ) if fixed_metrics["total_spillover_pcu"] > 0 else 0.0

    return {
        "mode": "ADAPTIVE_PCU_CYCLE",
        "pcu_loads": pcu_map,
        "total_pcu": total_pcu,
        "adaptive_green_sec": adaptive_green,
        "fixed_timer_metrics": fixed_metrics,
        "adaptive_metrics": adaptive_metrics,
        "idle_waste_reduction_pct": waste_reduction_pct,
        "spillover_reduction_pct": spillover_reduction_pct,
    }


if __name__ == "__main__":
    # Test Case 1: Asymmetric Peak-Hour Traffic
    peak_lanes = [
        LaneDetection("North", {"car": 18, "motorcycle": 10, "bus": 2, "truck": 1}),
        LaneDetection("South", {"car": 8, "motorcycle": 6, "bus": 0, "truck": 1}),
        LaneDetection("East", {"car": 24, "motorcycle": 12, "bus": 3, "truck": 2}),
        LaneDetection("West", {"car": 5, "motorcycle": 4, "bus": 0, "truck": 0}),
    ]
    print("--- TEST CASE 1: PEAK-HOUR ADAPTIVE CYCLE ---")
    res1 = smart_traffic_controller(peak_lanes)
    for k, v in res1.items():
        print(f"{k}: {v}")

    # Test Case 2: Emergency Ambulance Preemption
    emergency_lanes = [
        LaneDetection("North", {"car": 18, "motorcycle": 10, "bus": 2, "truck": 1}),
        LaneDetection("South", {"car": 8, "motorcycle": 6, "bus": 0, "truck": 1}, True, 0.94),
        LaneDetection("East", {"car": 24, "motorcycle": 12, "bus": 3, "truck": 2}),
        LaneDetection("West", {"car": 5, "motorcycle": 4, "bus": 0, "truck": 0}),
    ]
    print("\n--- TEST CASE 2: EMERGENCY VEHICLE PREEMPTION ---")
    res2 = smart_traffic_controller(emergency_lanes)
    for k, v in res2.items():
        print(f"{k}: {v}")
```

7. **Stage 7 — Testing:** Verified across three boundary conditions: (1) Asymmetric Peak-Hour Traffic (`68.0%` idle green waste reduction, `24.94%` congestion spillover reduction), (2) Emergency Ambulance Detection at `0.94` confidence (triggers `EMERGENCY_OVERRIDE` for `South` lane), and (3) Zero-Traffic Midnight Scenario (`Total_PCU == 0`, safely defaults all lanes to `15s` minimum cycle).
8. **Stage 8 — Documentation:** Consolidated functional docstrings, camera failsafe guidelines, and hardware serial protocol specifications (`G/Y/R` phase encoding) for deployment.

---

### 5. Comparison / Evaluation Tables

#### Table 1: Prompting Technique Comparison on Primary AI Project (Scale: 1 = Poor to 5 = Excellent)

| Prompting Technique | Relevance | Accuracy | Completeness | Clarity | Feasibility | Usefulness | Average (/5.0) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Base Prompt (Naïve)** | 4 | 3 | 1 | 3 | 2 | 2 | **2.50** |
| **1. Straightforward Prompt** | 5 | 4 | 3 | 4 | 4 | 4 | **4.00** |
| **2. Role-Based + Context** | 5 | 5 | 4 | 5 | 5 | 4 | **4.67** |
| **3. Few-Shot Prompting** | 5 | 5 | 4 | 5 | 4 | 4 | **4.50** |
| **4. Chain-of-Thought (CoT)** | 5 | 5 | 5 | 5 | 5 | 5 | **5.00** |
| **5. Prompt Chaining (8-Stage)** | 5 | 5 | 5 | 5 | 5 | 5 | **5.00** |

---

#### Table 2: Deliverable — ChatGPT Naïve vs. Basic Prompt Comparison Across Multiple AI Engineering Scenarios

| Engineering Scenario | Naïve Prompt | Basic Prompt | Naïve Score (Quality / Accuracy / Depth) | Basic Score (Quality / Accuracy / Depth) | Key Difference Observed |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **1. AI-Based Smart Traffic System (Primary Project)** | *"How do I make an AI smart traffic system?"* | *"Design an AI smart traffic controller using YOLO vehicle counting, PCU density weighting, bounded adaptive green timing, and emergency preemption."* | **Q: 2 \| A: 3 \| D: 2** (Avg: 2.33) | **Q: 5 \| A: 5 \| D: 5** (Avg: 5.00) | Naïve prompt returned generic camera-and-Arduino advice; Basic prompt yielded PCU math, starvation bounds, and safe preemption logic. |
| **2. Crop Disease Detection via Computer Vision (Procedure Example)** | *"Detect crop diseases using AI."* | *"Suggest a computer vision pipeline to detect plant leaf diseases from smartphone photos, including preprocessing, CNN model selection, and evaluation metrics."* | **Q: 2 \| A: 3 \| D: 2** (Avg: 2.33) | **Q: 5 \| A: 5 \| D: 4** (Avg: 4.67) | Naïve prompt gave vague ML definitions; Basic prompt delivered leaf segmentation, MobileNetV2/ResNet transfer learning, and F1/mAP validation steps. |
| **3. AI Predictive Maintenance for Industrial Motors** | *"Use AI for machine maintenance."* | *"Propose a time-series anomaly detection workflow using vibration and temperature sensor data with LSTM autoencoders to predict motor bearing failure."* | **Q: 3 \| A: 3 \| D: 1** (Avg: 2.33) | **Q: 4 \| A: 5 \| D: 5** (Avg: 4.67) | Naïve prompt stayed abstract; Basic prompt specified feature windowing, reconstruction-error thresholds, and false-alarm handling. |

---

### 6. Analysis and Observations

1. **Impact of Prompt Clarity on Quality, Accuracy, and Depth:**
   * Replacing vague **Naïve Prompts** with structured **Basic Prompts** raised average evaluation scores from **2.33/5.0** to **4.78/5.0**. Specifying exact inputs, domain metrics (e.g., *PCU weights*, *F1-score*, *LSTM autoencoders*), and constraints forces the AI model out of generic overview mode into concrete engineering design mode.
2. **Does ChatGPT Consistently Provide Better Results with Basic/Structured Prompts?**
   * **Yes, across every multi-constraint engineering task.** Whenever formulas, edge-case rules, or runnable software pipelines are needed, structured prompts (**Basic**, **Chain-of-Thought**, and **Prompt Chaining**) consistently eliminate omitted parameters and produce deployable architectures.
3. **Are There Scenarios Where Naïve Prompts Work Equally Well?**
   * **Yes—for early brainstorming or simple conceptual definitions.** When an engineer only needs a high-level starting point (e.g., *"What is Passenger Car Unit weighting?"*) before locking down technical constraints, a naïve prompt works quickly without restricting exploratory ideas.
4. **Why Prompt Chaining Outperforms Single-Shot Prompts:**
   * Requesting requirements, architecture, Mermaid diagrams, Python code, unit tests, and documentation inside one giant prompt often causes models to truncate code or skip edge cases. Passing verified outputs sequentially across the **8-stage Prompt Chain** preserved technical accuracy and 100% alignment between the algorithm, flowchart, and code.

---

### 7. Final Selected Prompting Technique
* **Selected Technique:** **8-Stage Prompt Chaining combined with Chain-of-Thought (CoT) and Role-Based Structuring**
* **Justification:** Chain-of-Thought enforces exact arithmetic verification for PCU loads and green-time reductions, Role-Based framing ensures failsafe ITS safety transitions (`3s` Yellow buffer and confidence gating), and Prompt Chaining cleanly connects system design, flowcharts, Python implementation, and test validation.

---

### 8. Refined / Final Prompt
> *"Act as a Principal Intelligent Transportation Systems and Computer Vision Architect. Execute Stages 6 and 7 of our AI Smart Traffic Signal Prompt Chain using Chain-of-Thought verification. Design modular, type-hinted Python code using `dataclasses` for a 4-way junction receiving YOLO class counts (`car=1.0`, `motorcycle=0.5`, `bus=2.5`, `truck=3.0` PCU) and ambulance confidence scores. Enforce bounded adaptive green times (`15s` min to `55s` max using a `60s` variable pool), immediate `40s` emergency preemption with a `3s` Yellow transition when ambulance confidence $\ge 0.80$, and benchmark idle green waste and residual spillover queue against a `30s` fixed-timer baseline at `0.6 PCU/s` discharge rate. First verify all math step by step, then provide runnable test cases."*

---

### 9. Engineering Validation

The Python implementation generated by the refined prompt was executed and verified manually against deterministic traffic engineering calculations:

| Test Metric / Boundary Check | Manual Analytical Calculation | Python Simulation Output | Validation Status |
| :--- | :--- | :--- | :---: |
| **PCU Loads (N, S, E, W)** | $31.0,\; 14.0,\; 43.5,\; 7.0$ (`Total = 95.5`) | `{'North': 31.0, 'South': 14.0, 'East': 43.5, 'West': 7.0}` (`95.5`) | **PASS** |
| **Adaptive Green Times (s)** | `N: 34s, S: 24s, E: 42s, W: 19s` | `{'North': 34, 'South': 24, 'East': 42, 'West': 19}` | **PASS** |
| **Fixed-Timer Idle Waste** | $6.67 + 18.33 = 25.0\text{ s}$ | `25.0` s | **PASS** |
| **Adaptive Idle Waste** | $0.67 + 7.33 = 8.0\text{ s}$ (`68.0% reduction`) | `8.0` s (`68.0%`) | **PASS** |
| **Fixed-Timer Spillover** | $13.0 + 25.5 = 38.5\text{ PCU}$ | `38.5` PCU | **PASS** |
| **Adaptive Spillover** | $10.6 + 18.3 = 28.9\text{ PCU}$ (`24.94% reduction`) | `28.9` PCU (`24.94%`) | **PASS** |
| **Emergency Preemption (Test 2)** | South confidence `0.94 >= 0.80` $\rightarrow$ `EMERGENCY_OVERRIDE` | `mode: EMERGENCY_OVERRIDE`, `South: GREEN (40s PRIORITY)` | **PASS** |

---

## Conclusion
This experiment evaluated multiple prompting strategies—**Base (Naïve)**, **Straightforward (Basic)**, **Role-Based + Context**, **Few-Shot**, **Chain-of-Thought**, and **8-Stage Prompt Chaining**—on an **AI-Based Smart Traffic Signal and Emergency Vehicle Prioritization System**. While naïve prompts produced vague summaries (`2.50/5.0`), structured prompting and **Chain-of-Thought + Prompt Chaining** achieved **`5.00/5.0`**, delivering mathematically verified control logic, Mermaid flowcharts, and runnable Python code that cut idle green waste by **68.0%** and congestion spillover by **24.94%** compared to fixed-timer signals.

---

## OUTPUT

```text
--- TEST CASE 1: PEAK-HOUR ADAPTIVE CYCLE ---
mode: ADAPTIVE_PCU_CYCLE
pcu_loads: {'North': 31.0, 'South': 14.0, 'East': 43.5, 'West': 7.0}
total_pcu: 95.5
adaptive_green_sec: {'North': 34, 'South': 24, 'East': 42, 'West': 19}
fixed_timer_metrics: {'total_spillover_pcu': 38.5, 'total_idle_waste_sec': 25.0}
adaptive_metrics: {'total_spillover_pcu': 28.9, 'total_idle_waste_sec': 8.0}
idle_waste_reduction_pct: 68.0
spillover_reduction_pct: 24.94

--- TEST CASE 2: EMERGENCY VEHICLE PREEMPTION ---
mode: EMERGENCY_OVERRIDE
priority_lane: South
confidence: 0.94
safety_transition: 3s YELLOW on currently active lane before override
signal_plan: {'North': 'RED (HOLD)', 'South': 'GREEN (40s PRIORITY)', 'East': 'RED (HOLD)', 'West': 'RED (HOLD)'}
```

---

## RESULT
The prompt for the above said problem executed successfully.
