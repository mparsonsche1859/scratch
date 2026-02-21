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
