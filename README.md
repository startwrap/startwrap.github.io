# START: Learning-based Robotic Gift Wrapping

This is the repository for the project page of **Learning-based Robotic Gift Wrapping: A Unified Control Policy with Residual Force Control**.

Submitted to *IEEE Transactions on Automation Science and Engineering (T-ASE)*.

## Overview

**START** (Sub-task Aware Robotic Transformer) is a unified imitation learning policy for long-horizon deformable object manipulation. It jointly generates Cartesian actions and predicts phase-transition timing, conditioned on a discrete phase identifier supplied by an LLM-based planner. A residual reinforcement learning module (Soft Actor-Critic) refines the nominal actions using force–torque feedback, enabling compliant execution across varying paper stiffness.

**Key results:**
- 97.3% full-task success over 150 real-world gift-wrapping trials
- 0.960 mean Paper Integrity (PI) score — near-zero tearing
- 10% success for the language-conditioned ACT baseline (LC-ACT) under identical conditions
- 80–85% success for conventional hierarchical controllers
- Mean task completion time: 1 min 55 s

## BibTeX

```bibtex
@article{start2026giftwrapping,
  author    = {Anonymous},
  title     = {Learning-based Robotic Gift Wrapping: A Unified Control Policy
               with Residual Force Control},
  journal   = {IEEE Transactions on Automation Science and Engineering},
  year      = {2026},
}
```

## Website

Project page: [https://startwrap.github.io/](https://startwrap.github.io/)

The project page is built using the [Nerfies website template](https://github.com/nerfies/nerfies.github.io).

## License

<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br />
This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.
