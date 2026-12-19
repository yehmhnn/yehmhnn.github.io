---
title: "Moore's Law"
created: "2026-11-12 12:38"
tags file:
---
# The Definition (What)

**Moore's Law** is the observation that the number of transistors (tiny electronic switches) that can economically fit on a computer chip tends to double approximately every two years.

# Why It Is Important (Why)

Transistors are the fundamental building blocks of processors. More transistors allow chips to perform more complex computations and integrate additional functionality.

However, increasing computing capability traditionally required more physical components, making computers larger and more expensive.

Moore's Law describes a trend that changed this:

- **Higher transistor density:** More computing components fit into a similar chip area.
- **Lower cost per transistor:** Manufacturing improvements historically made individual transistors cheaper.
- **Predictable technological progress:** The semiconductor industry could plan research, investments, and product development around an expected rate of improvement.

This helped drive decades of increasingly powerful and affordable computers, smartphones, and other electronic devices.

Importantly, Moore's Law does not itself cause these improvements. It describes a historical trend that semiconductor manufacturers worked to sustain.

# How It Works (How)

## 1. Make Transistors Smaller

Advances in semiconductor manufacturing allow transistors to become smaller.

As individual transistors occupy less area, manufacturers can place more of them on a chip of approximately the same size.

This increases **transistor density**, meaning the number of transistors per unit area.

Moore's Law describes how rapidly the economically achievable transistor count has historically increased.

## 2. Double the Transistor Count

The commonly used formulation predicts that transistor counts double approximately every two years.

This can be expressed as:

$$
N(t) = N_0 \cdot 2^{t/T}
$$

Where:

- $N(t)$ = transistor count after $t$ years.
- $N_0$ = initial transistor count.
- $t$ = elapsed time in years.
- $T$ = doubling period, approximately 2 years.

The exponent $t/T$ represents the number of doubling periods.

For example, suppose a chip initially contains 1 billion transistors.

After 6 years:

$$
N(6) = 10^9 \cdot 2^{6/2}
$$

$$
N(6) = 10^9 \cdot 8 = 8 \times 10^9
$$

The predicted transistor count increases from **1 billion to 8 billion**.

This is exponential growth: the transistor count doubles repeatedly rather than increasing by a fixed amount.

## 3. Use Additional Transistors

More transistors provide opportunities to improve chip capabilities.

Manufacturers can use them to build:

- **More processing cores:** Execute more tasks in parallel.
- **Larger caches:** Store frequently accessed data closer to the processor.
- **More complex circuits:** Support additional functionality and specialized computations.

However, doubling transistor count does not automatically double processing speed.

Actual performance also depends on clock frequency, processor architecture, memory, software, and power constraints.

# Additional Insights

## Direct Comparison

Moore's Law is closely related to Dennard Scaling, but they describe different aspects of semiconductor progress.

| Concept | Main Idea |
|---|---|
| **Moore's Law** | Transistor counts approximately double every two years. |
| **Dennard Scaling** | Shrinking transistors allows greater density and faster switching without increasing power consumption per unit area. |

**Key distinction:**

- Moore's Law describes how transistor counts increase.
- Dennard Scaling explains why smaller transistors could historically become faster and more energy-efficient.

Dennard Scaling began breaking down in the mid-2000s, while transistor counts continued increasing.

This helps explain why modern processors increasingly rely on multiple cores rather than continuously increasing clock speeds.

## Major Limitations

**Moore's Law is an empirical observation, not a physical law.**

Its historical pace is increasingly difficult to sustain because:

- **Physical limitations:** Extremely small transistors encounter quantum effects, leakage currents, and manufacturing challenges.
- **Rising manufacturing costs:** Advanced chip fabrication requires increasingly expensive equipment and processes.
- **Power constraints:** Additional transistors can increase power consumption and heat generation.

Consequently, transistor density improvements have become more difficult and expensive, and the historical doubling schedule is no longer a reliable universal prediction.

Chipmakers increasingly use architectural improvements, specialized processors, and advanced packaging to continue improving computing capabilities.

## Common Misconceptions

- **"Moore's Law means computers become twice as fast every two years."**
  - Incorrect. It concerns transistor counts, not directly computing performance.

- **"Moore's Law is a fundamental law of physics."**
  - Incorrect. It is an observed technological and economic trend, originally proposed by Gordon Moore in 1965.

- **"More transistors always mean a better processor."**
  - Incorrect. Performance depends on how effectively the transistors are used.

**Core takeaway:** Moore's Law describes the exponential growth of transistor counts that historically drove semiconductor progress, but it does not guarantee proportional improvements in computing performance or continued growth at the same rate.