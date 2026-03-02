This project presents a Monte Carlo–based race strategy simulation designed to model overtaking probability under dynamic race conditions. The simulation captures the interaction between race state variability, energy deployment decisions, and strategic risk appetite.

Each scenario simulates a short race segment with stochastic gap evolution, battery consumption and regeneration, as well as event-driven conditions such as rain phases and Safety Car windows. Overtaking attempts are triggered when gap and energy thresholds are met, and success is determined by whether the pursuing car closes the gap to zero within the simulated window.

Two strategic profiles are implemented: an aggressive mode that attempts earlier and more frequently, and a conservative mode that waits for tighter proximity before committing energy. The resulting comparison highlights how threshold design and risk behavior significantly influence overall success rates.

The project demonstrates applied probabilistic modeling, conditional logic structuring, and strategy-based outcome analysis using Python, Pandas, and Matplotlib. It is intended as a conceptual exploration of race strategy dynamics under uncertainty rather than a deterministic performance model.
