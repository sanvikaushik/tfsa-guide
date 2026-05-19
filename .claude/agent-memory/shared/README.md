# Shared Agent Memory

This directory holds cross-agent user profiles written by the intake-agent and read by all other agents in the pipeline.

**Written by**: intake-agent (after every completed intake session)  
**Read by**: tfsa-goal-collector, Safety Agent, Optimizer Agent, Coordinator Agent

One file per user: `user_{firstname}_profile.md`. Overwritten on each new intake session.
