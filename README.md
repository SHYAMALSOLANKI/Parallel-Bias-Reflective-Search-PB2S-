# Parallel-Bias Reflective Search (PB2S)

Parallel-Bias Reflective Search is a meta-cognitive search framework that explores solution spaces through parallel hypothesis generation with opposing biases, continuous reflection on search progress, and adaptive strategy refinement. The system generates multiple search trajectories simultaneously—each biased toward different solution characteristics—while maintaining a reflection layer that evaluates progress, identifies promising directions, and synthesizes insights across parallel explorations to converge on optimal solutions.

## Quickstart

```bash
# Clone and setup
git clone <repository-url>
cd pb2s
pip install -r requirements.txt

# Run search
python main.py --problem <problem_definition> --biases <bias_config>
```

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Problem Definition                    │
└────────────────────┬────────────────────────────────────┘
                     │
         ┌───────────┴───────────┬───────────┐
         ▼                       ▼           ▼
    ┌─────────┐            ┌─────────┐  ┌─────────┐
    │ Bias A  │            │ Bias B  │  │ Bias N  │
    │ Search  │            │ Search  │  │ Search  │
    └────┬────┘            └────┬────┘  └────┬────┘
         │                      │            │
         └──────────┬───────────┴────────────┘
                    ▼
         ┌─────────────────────┐
         │  Reflection Layer   │
         │  - Progress Eval    │
         │  - Bias Synthesis   │
         │  - Strategy Adapt   │
         └──────────┬──────────┘
                    ▼
         ┌─────────────────────┐
         │  Solution Synthesis │
         └─────────────────────┘
```

## Key Features

- **Parallel Exploration**: Multiple biased search paths executed concurrently
- **Meta-Cognitive Reflection**: Continuous evaluation and strategy adjustment
- **Bias Synthesis**: Cross-pollination of insights from diverse approaches
- **Adaptive Convergence**: Dynamic resource allocation to promising directions

## License

MIT
