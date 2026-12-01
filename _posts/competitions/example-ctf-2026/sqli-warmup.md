---
layout: challenge
title: "SQLi Warmup"
date: 2026-11-30
tags: [sqli, web, ctf]
competition: "ExampleCTF 2026"
competition_url: /2026/11/30/index/
competition_logo: /assets/images/competitions/example-ctf-2026/logo.png
category: web
points: 100
difficulty: easy
excerpt: "Classic UNION-based SQL injection on a login form."
---

## Overview

Simple login form with no input sanitisation. Classic UNION-based injection.

## Enumeration

The login endpoint returns a different error message when the username exists, leaking column count.

```bash
' UNION SELECT NULL,NULL-- -
```

...
