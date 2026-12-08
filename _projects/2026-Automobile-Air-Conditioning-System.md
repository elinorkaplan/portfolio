---
layout: project
title: Automobile Air-Conditioning System
description: R-134a Baseline and Conversion to R-1234yf
technologies:
  - "MAE 2210: Thermodynamics"
  - Machining
featured: false   # change to true to always show this project on your home page
image: /assets/images/thermo-header.png
imagealt: Illustration of a boxy, faceted spacecraft with glowing blue thrusters and portholes, drifting past two moons
---

"""
MAE 2210 – Homework #11
Automotive Air-Conditioning System: R-134a to R-1234yf Conversion
=================================================================

Description
-----------
Tasked to analyze an automotive vapor-compression refrigeration cycle using
R-1234yf as a replacement refrigerant for R-134a. Here I calculate
operating pressures, refrigerant state properties, cycle performance,
and compares the results against the provided R-134a baseline.

Given
-----
    Refrigeration capacity ............ 6.50 kW
    Evaporator temperature ............ 5 °C
    Condenser temperature ............. 50 °C
    Compressor isentropic efficiency .. 0.75

Assumptions
-----------
    - Saturated vapor enters the compressor.
    - Saturated liquid exits the condenser.
    - Expansion through the valve is isenthalpic (h4 = h3).
    - Pressure losses are negligible.
    - Steady-state operation.

Property Data
-------------
    R-1234yf properties are taken exclusively from the provided
    MAE 2210 property tables.

Analysis
--------
    Part A – Operating pressures and pressure ratio
    Part B – Refrigerant state properties
    Part C – Refrigeration cycle performance
    Part D – Comparison with the R-134a baseline

Units
-----
    Pressure ............... bar
    Temperature ............ °C
    Enthalpy ............... kJ/kg
    Entropy ................ kJ/(kg·K)
    Specific volume ........ m³/kg
    Mass flow rate ......... kg/s
    Power / heat transfer .. kW
"""

# ----------------------------------------------------------------------
# GIVEN DATA
# ----------------------------------------------------------------------
Q_EVAP = 6.50       # Refrigeration capacity [kW]
T_EVAP = 5.0        # Evaporator temperature [°C]
T_COND = 50.0       # Condenser temperature [°C]
ETA_C = 0.75        # Compressor isentropic efficiency [-]

# ----------------------------------------------------------------------
# R-1234yf PROPERTY DATA (from MAE 2210 tables)
# Fill in every value below. Leave nothing as None.
# ----------------------------------------------------------------------
YF = {
    "P_evap": None,   # Saturation pressure at T_EVAP [bar]
    "P_cond": None,   # Saturation pressure at T_COND [bar]
    "h1": None,       # Sat. vapor at P_evap [kJ/kg]
    "s1": None,       # Sat. vapor at P_evap [kJ/(kg·K)]
    "v1": None,       # Sat. vapor at P_evap [m³/kg]
    "h2s": None,      # Superheated vapor at P_cond, s = s1 [kJ/kg]
    "h3": None,       # Sat. liquid at P_cond [kJ/kg]
}

# ----------------------------------------------------------------------
# R-134a BASELINE (provided with the assignment)
# ----------------------------------------------------------------------
R134A = {
    "P_evap": None,     # [bar]
    "P_cond": None,     # [bar]
    "m_dot": None,      # [kg/s]
    "W_comp": None,     # [kW]
    "COP": None,        # [-]
}


def check_inputs(*tables):
    """Stop early if any table value has not been filled in."""
    missing = [k for t in tables for k, v in t.items() if v is None]
    if missing:
        raise ValueError(f"Missing property values: {', '.join(missing)}")


def analyze_cycle(p):
    """Return cycle results for a property dictionary p."""
    # Part A
    pressure_ratio = p["P_cond"] / p["P_evap"]

    # Part B
    h1, h2s, h3 = p["h1"], p["h2s"], p["h3"]
    h2 = h1 + (h2s - h1) / ETA_C      # actual compressor exit enthalpy
    h4 = h3                           # isenthalpic expansion

    # Part C
    q_evap = h1 - h4                  # refrigeration effect [kJ/kg]
    m_dot = Q_EVAP / q_evap           # mass flow rate [kg/s]
    w_comp = h2 - h1                  # specific compressor work [kJ/kg]
    W_comp = m_dot * w_comp           # compressor power [kW]
    Q_cond = m_dot * (h2 - h3)        # condenser heat rejection [kW]
    cop = Q_EVAP / W_comp
    vol_flow = m_dot * p["v1"]        # compressor inlet volume flow [m³/s]

    return {
        "pressure_ratio": pressure_ratio,
        "h2": h2, "h4": h4,
        "q_evap": q_evap, "m_dot": m_dot,
        "W_comp": W_comp, "Q_cond": Q_cond,
        "COP": cop, "vol_flow": vol_flow,
    }


def percent_diff(new, base):
    return 100.0 * (new - base) / base


def main():
    check_inputs(YF, R134A)
    r = analyze_cycle(YF)

    print("=" * 60)
    print(" MAE 2210 HW #11 – R-1234yf Automotive A/C Analysis")
    print("=" * 60)

    print("\nPart A – Operating Pressures")
    print(f"  Evaporator pressure : {YF['P_evap']:.3f} bar")
    print(f"  Condenser pressure  : {YF['P_cond']:.3f} bar")
    print(f"  Pressure ratio      : {r['pressure_ratio']:.3f}")

    print("\nPart B – State Properties")
    print(f"  h1 = {YF['h1']:.2f}  h2s = {YF['h2s']:.2f}  h2 = {r['h2']:.2f}")
    print(f"  h3 = {YF['h3']:.2f}  h4 = {r['h4']:.2f}   [kJ/kg]")

    print("\nPart C – Cycle Performance")
    print(f"  Refrigeration effect : {r['q_evap']:.2f} kJ/kg")
    print(f"  Mass flow rate       : {r['m_dot']:.4f} kg/s")
    print(f"  Compressor power     : {r['W_comp']:.3f} kW")
    print(f"  Condenser heat       : {r['Q_cond']:.3f} kW")
    print(f"  COP                  : {r['COP']:.3f}")
    print(f"  Inlet volume flow    : {r['vol_flow']:.5f} m³/s")

    print("\nPart D – Comparison with R-134a Baseline")
    print(f"  {'Quantity':<22}{'R-134a':>10}{'R-1234yf':>12}{'% Diff':>10}")
    rows = [
        ("Evap. pressure [bar]", R134A["P_evap"], YF["P_evap"]),
        ("Cond. pressure [bar]", R134A["P_cond"], YF["P_cond"]),
        ("Mass flow [kg/s]", R134A["m_dot"], r["m_dot"]),
        ("Compressor power [kW]", R134A["W_comp"], r["W_comp"]),
        ("COP [-]", R134A["COP"], r["COP"]),
    ]
    for name, base, new in rows:
        print(f"  {name:<22}{base:>10.3f}{new:>12.3f}{percent_diff(new, base):>9.1f}%")


if __name__ == "__main__":
    main()
