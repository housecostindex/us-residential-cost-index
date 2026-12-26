# U.S. Residential Cost Index Dataset (2027 Planning Reference)

Open reference tables for U.S. residential construction labor multipliers (50 states + Washington, D.C.), six BLS OEWS construction trade medians, FRED monthly price-drift baselines, and national unit planning benchmarks.

- **Interactive Calculator Hub (Free, No Sign-Up, No Phone Number)**: [https://housecostindex.com/](https://housecostindex.com/)
- **Static Reference Cheat Sheet (GitHub Pages)**: [https://housecostindex.github.io/us-residential-cost-index/](https://housecostindex.github.io/us-residential-cost-index/)
- **Methodology & Drift Log**: [https://housecostindex.com/methodology](https://housecostindex.com/methodology)

## Files in This Repository

| File | Description |
| :--- | :--- |
| `data/us-state-labor-multipliers-2027.csv` | All 50 U.S. states + DC with `labor_multiplier`, `material_multiplier`, `permit_multiplier`, climate zone, and BLS OEWS hourly medians across 6 trades (`47-2031`, `47-2051`, `47-2111`, `47-2152`, `47-2181`, `49-9021`). |
| `data/us-remodel-trade-benchmarks-2027.json` | National 1.00× material & labor unit rates across Builder Grade, Mid-Range, and High-End tiers plus Nov 2026 St. Louis Fed FRED PPI/wage series baselines. |
| `docs/index.html` | Standalone printable reference sheet indexing all 51 jurisdictions and 10 residential trade benchmarks. |

## State Labor Multiplier Extremes (National = 1.00×)

**Highest labor indices:** MA (1.37×), IL (1.36×), HI (1.35×), AK (1.30×), DC (1.24×)  
**Lowest labor indices:** AR (0.83×), MS (0.84×), SD (0.84×), AL (0.84×), WV (0.84×)

## Trade Calculators Powered by This Dataset

- [Home Remodel & Renovation Cost Calculator](https://housecostindex.com/)
- [Bathroom Remodel Cost Calculator](https://housecostindex.com/bathroom-remodel-cost-calculator)
- [Kitchen Remodel Cost Calculator](https://housecostindex.com/kitchen-remodel-cost-calculator)
- [Home Addition Cost Calculator](https://housecostindex.com/home-addition-cost-calculator)
- [Roof Replacement Cost Calculator](https://housecostindex.com/roof-replacement-cost-calculator)
- [Concrete Slab Cost Calculator](https://housecostindex.com/concrete-slab-cost-calculator)
- [HVAC Replacement Cost Calculator](https://housecostindex.com/hvac-replacement-cost-calculator)
- [Window Replacement Cost Calculator](https://housecostindex.com/window-replacement-cost-calculator)
- [Garage Door Replacement Cost Calculator](https://housecostindex.com/garage-door-replacement-cost-calculator)
- [Fence Cost Calculator per Foot](https://housecostindex.com/fence-cost-calculator)

## License & Contact

Data tables released under **CC0-1.0**. Send redacted contractor bid corrections to `contact@housecostindex.com`.
