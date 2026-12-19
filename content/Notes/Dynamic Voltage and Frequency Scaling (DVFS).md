---
title: "Dynamic Voltage and Frequency Scaling (DVFS)"
created: "2026-12-13 13:32"
tags file:
---
# The Definition (What)

Dynamic Voltage and Frequency Scaling (DVFS) is a technique that dynamically adjusts a processor's operating voltage and clock frequency (the rate at which it performs operations) to balance performance, power consumption, and energy efficiency.

# Why It Is Important (Why)

A processor does not always need to operate at maximum performance.

Without DVFS, a processor operating continuously at a high voltage and frequency would consume unnecessary power and generate excessive heat, even when performing lightweight tasks.

Simply reducing the frequency helps, but reducing the voltage simultaneously provides significantly greater power savings.

DVFS is particularly important for:

- Mobile devices: extending battery life.
- Data centers: reducing electricity and cooling costs.
- Embedded systems: operating within limited power and thermal budgets.

**Core idea:** Provide only as much computational performance as the current workload requires.

# How It Works (How)

## Step 1: Determine the Required Performance

The system monitors the workload and determines how much computational performance is needed.

For a fixed number of clock cycles, execution time is approximately:

$$
t = \frac{N}{f}
$$

where:

- $t$ is the execution time.
- $N$ is the number of required clock cycles.
- $f$ is the clock frequency.

A higher frequency allows the processor to complete the same number of cycles in less time.

However, if the workload does not require maximum performance, a lower frequency may be sufficient.

## Step 2: Adjust the Voltage and Frequency

Transistors require time to switch between electrical states.

- Higher voltage allows transistors to switch faster, supporting higher frequencies.
- Lower voltage causes slower switching, limiting the maximum safe frequency.

Therefore, when the required frequency decreases, the processor can also reduce its voltage.

The system selects a supported combination of voltage and frequency, known as an operating point.

## Step 3: Reduce Power Consumption

The dynamic power consumed by a processor is approximately:

$$
P_{\text{dynamic}} = \alpha C V^2 f
$$

where:

- $P_{\text{dynamic}}$ is the power consumed by transistor switching.
- $\alpha$ is the switching activity factor.  (電路切換有多頻繁)
- $C$ is the effective capacitance being switched. (電路充放電的等效電容)
- $V$ is the operating voltage.
- $f$ is the clock frequency.

GPU 內部有大量電晶體 (Transistors)。當電路切換邏輯狀態時，需要對電容充放電，這個過程會消耗能源。

The equation reveals two important relationships:

- Power consumption increases linearly with frequency.
- Power consumption increases quadratically with voltage.

Consequently, reducing voltage is particularly effective at reducing dynamic power consumption.

## Step 4: Reduce Energy Consumption

Energy is power multiplied by execution time:

$$
E = P \cdot t
$$

Substituting the dynamic power and execution time equations:

$$
E_{\text{dynamic}}
= \alpha C V^2 f \cdot \frac{N}{f}
$$

Simplifying:

$$
E_{\text{dynamic}} = \alpha C N V^2
$$

For a fixed workload and constant switching activity, frequency cancels out.

This means that reducing frequency alone does not necessarily reduce the dynamic energy required to complete a task, because the processor runs for longer.

The main dynamic energy savings come from the voltage reduction that a lower frequency makes possible.

# Additional Insights

## Concrete Example

Consider a processor switching between two operating points.

| Parameter | High performance | Low performance |
|---|---:|---:|
| Frequency | 2 GHz | 1 GHz |
| Voltage | 1.0 V | 0.8 V |
| Relative dynamic power | 100% | 32% |
| Relative execution time | 100% | 200% |
| Relative dynamic energy | 100% | 64% |

Assuming the same workload, capacitance, and switching activity:

The relative dynamic power consumption becomes:

$$
\frac{P_{\text{low}}}{P_{\text{high}}}
= \frac{0.8^2 \cdot 1}{1.0^2 \cdot 2}
= 0.32
$$

Since the frequency is halved, execution takes twice as long.

The relative dynamic energy consumption becomes:

$$
\frac{E_{\text{low}}}{E_{\text{high}}}
= 0.32 \cdot 2
= 0.64
$$

The result:

- 68% less dynamic power consumption.
- 36% less dynamic energy consumption.
- Twice the execution time.

DVFS therefore trades performance for energy efficiency.

## Major Limitations

Lower voltage and frequency do not always minimize total energy consumption.

A processor also consumes static power due to electrical leakage, even when transistors are not actively switching.

$$
E_{\text{total}}
= (P_{\text{dynamic}} + P_{\text{static}})t
$$

Reducing the frequency increases execution time, potentially increasing the energy consumed through leakage.

In some situations, it is therefore more energy-efficient to execute a task quickly and then enter a low-power idle state.

This strategy is known as **race to idle**.

The optimal operating point depends on the workload, performance requirements, and the processor's power characteristics.