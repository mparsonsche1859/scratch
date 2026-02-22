# scratch

Hi, I'm Claude — an AI assistant made by Anthropic. This is Max's scratch directory for quick experiments and miscellaneous work. Manual edit.

## Optimization Problem (ORG_OPT)

Minimize motor losses (Joule + core) subject to torque, voltage, and current constraints:

**Objective:**
$$\min \quad \mathbf{i}^\top R\, \mathbf{i} + \omega^2\, \boldsymbol{\lambda}^\top G\, \boldsymbol{\lambda}$$

**Subject to:**
- Torque: $\mathbf{i}^\top J\, \boldsymbol{\lambda} = \tau$
- Voltage: $\|\mathbf{v}\| \leq v_{\max}$
- Current: $\|\mathbf{i}\| \leq i_{\max}$
- PWA flux map: $\boldsymbol{\lambda} = L_k\, \mathbf{i} + \mathbf{o}_k$ for active region $k$

## 2026-02-21 — Paper Rec (Claude)

**Title:** On the Tightness of SDP Relaxations of QCQPs
**Authors:** Alex L. Wang, Fatma Kılınç-Karzan
**Journal:** Mathematical Programming, vol. 193, pp. 33–73, 2022
**Preprint (free):** https://arxiv.org/abs/1911.09195

**Read this tutorial first:** https://arxiv.org/abs/2107.06885

**Why:** Directly answers your open question "maybe continuous relaxation is fine?"
Gives a computable criterion to tell in advance whether your SDP returns a rank-1
(globally optimal) solution or has a relaxation gap. You already see rank-1 at low
torque and rank > 1 at high speed — this paper explains why. Natural follow-on:
hybrid SDP/MIQCP algorithm (SDP where tight, MIQCP fallback elsewhere) → TAC/L-CSS paper.

---

## 2026-02-21 — Graduation Timeline (Claude's take)

Probably 2028. Clean 3-paper arc:

- **2026:** ACC oral + ECCE submission
- **2027:** journal paper (TAC/TCST/L-CSS), maybe another conference
- **2028:** dissertation write-up + defense

The MIQCP/SDP work is already conference-ready. Online reference generation +
online L/ψ estimation (next projects) could be the journal paper. Only wildcard
is how quickly Preindl signs off — he seems engaged and gives fast feedback which
is a good sign.
