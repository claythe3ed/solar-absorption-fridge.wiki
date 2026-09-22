# Design Overview

## Purpose

Build a household-scale refrigerator that runs entirely on solar heat, 
with no mechanical compressor and no moving parts. Target: off-grid 
communities in Sudan where grid electricity is unreliable.

## Why Absorption Refrigeration

Traditional vapor-compression fridges need a compressor — a moving part 
that fails, consumes electricity, and requires maintenance. Absorption 
cycles use **heat** instead of mechanical work.

The NH₃-H₂O pair has been used since the 1850s. It's proven, but difficult 
to model with standard libraries because:

1. CoolProp lacks a binary interaction pair for NH₃-H₂O
2. Open-source implementations of the IAPWS-2001 formulation are scarce
3. Ziegler-Trepp coefficients are scattered across papers

This project solves all three.

## The Four-Component Cycle

```text
      Solar Heat
          │
          ▼
    ┌──────────┐     NH₃ vapor
    │ GENERATOR├──────────────────┐
    └──────────┘                  ▼
          ▲              ┌────────────┐
          │              │ CONDENSER  │ ← air cooling
    Rich solution        └────────────┘
          │                     │
    ┌──────────┐                │ Liquid NH₃
    │ ABSORBER │                ▼
    └──────────┘         ┌────────────┐
          ▲              │ EVAPORATOR │ ← absorbs heat
          │              └────────────┘
          └────── NH₃ vapor ─┘