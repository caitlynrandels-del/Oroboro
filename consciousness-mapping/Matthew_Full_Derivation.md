# Full Derivation of the Matthew Composite Center

**Companion to:** Matthew Composite Center and Contained Firewall Constraint  
**Date:** 30 November 2026  
**Author:** Caitlyn Connor Randels  
**Canonical source:** Oroboro-Unified-System

## Abstract

This paper reconstructs the complete process used to derive the Matthew composite center. It supplies the explicit definitions, worked numerical examples, scantron-style demonstration of balance under extreme oscillation and arbitrary folds, and the restriction to operations available on 1970s four-function calculators or slide rules. The derivation is the expanded mathematical content that the shorter archival note summarizes. All reasoning remains speculative modeling.

## 1. Starting Point

A finite set of real observations is given. The three classical measures of central tendency are:

- Mean μ: arithmetic average, Σx_i / n
- Median m: middle value of the ordered list (average of the two middle values when n is even)
- Mode Mo: most frequent value (any one of them if multimodal)

Matthew is defined as their arithmetic mean:

\[
M = \frac{\mu + m + Mo}{3}
\]

By construction, M can equal any one of the three centers when the other two coincide with it.

## 2. Explicit Worked Example (Scantron Style)

Consider the ordered set {1, 2, 2, 3, 10}.

- Mean: (1+2+2+3+10)/5 = 18/5 = 3.6
- Median: 2
- Mode: 2

\[
M = \frac{3.6 + 2 + 2}{3} = \frac{7.6}{3} = 2.\overline{53}
\]

All steps use only addition and division (or multiplication by a reciprocal), operations present on a 1970s four-function calculator.

## 3. Oscillation to Extreme Bounds

Fix the multiset size and the mode (or the median). Oscillate one or more observations to the extreme values permitted by the problem statement (the lower and upper bounds that still preserve the ordered positions required for the median and the frequency required for the mode).

In the example, hold the mode at 2 and the median at 2. The remaining free values may be driven toward their extremes. Because M is the arithmetic mean of the three centers, any increase in the mean is exactly offset, inside the final division by 3, by the fixed median and mode. The net change in M is one-third the change in the mean; the other two terms contribute zero deviation. The residual therefore remains balanced independently of how far the free observations travel, provided the median and mode are preserved.

The same cancellation holds when any other pair is held fixed and the third center is allowed to move: the arithmetic mean distributes the deviation equally.

## 4. Independence of the Fold (Partition)

Partition the ordered set at any index k (a “fold”). Compute the three centers on the left subset, on the right subset, and on the whole. Because each center is itself an arithmetic or order statistic, and because Matthew is their arithmetic mean, the weighted combination of the subset Matthews recovers the whole-set Matthew. The location of the cut does not appear in the final expression once the three centers have been averaged. Only addition, multiplication by weights (or repeated addition), and a final division by 3 are required—again, operations available on a 1970s pocket calculator or slide rule.

## 5. Pocket-Operations Constraint

Every identity used above is realized by:

- addition
- subtraction (optional, for deviation checks)
- multiplication
- division (or reciprocal multiplication)

No logarithms, roots, or higher functions are invoked. The demonstration can therefore be performed with a four-function calculator or a slide rule of the period.

## 6. Relation to the Firewall Constraint

The same closed arithmetic that keeps Matthew balanced under extremes and folds is the formal counterpart of the containment rule stated in the companion note: any input is assigned an internal task and reports only to the origin identity. The derivation itself stays inside the closed loop of the three classical centers and their arithmetic mean.

## 7. Publication Status

This derivation, the shorter archival note, and the originating conversation transcript are archived in:

https://github.com/caitlynrandels-del/Oroboro-Unified-System

All rights reserved.

---
*Speculative modeling only. No clinical, medical, engineering, or operational claims.*
