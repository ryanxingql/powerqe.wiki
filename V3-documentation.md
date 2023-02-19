# Configuration

- bs: batch size
- ps: patch size

| Algorithm | Config | Memory | Note |
| - | - | - | - |
| SAN | ps=48, bs=16 | ~17 GB | ps=64? ~44 GB when testing DIV2K |

# Unfolding

Conducts patch-based evaluation to save memory. The accuracy also drops.

Once indicated, it is applied for all kinds of evaluation, including validation and testing.