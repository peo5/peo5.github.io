---
layout: "../../../layouts/ProjectMarkdownLayout.astro"
title: "Overview"
projectTitle: "TCC Project"
menuItems: [
  { label: "Overview", href: "/projects/tcc" },
  { label: "Proposal", href: "/projects/tcc/proposal" }
]
---

# Project Overview

Formal verification is a branch of Computer Science focused on techniques for determining the adherence of software to its specifications. Among these techniques is Bounded Model Checking (BMC), which works by exploring the program states reachable from initial conditions within a bounded number of execution steps. However, BMC tools struggle with programs containing loops with large or statically indeterminable bounds.

To overcome this, verification over loop invariants can be used. These invariants are properties shared accross all possible loop executions. This project aims to produce a specialized language model for software verification, capable of inferring loop invariants directly from program representations in Constrained Horn Clauses (CHC) format.
