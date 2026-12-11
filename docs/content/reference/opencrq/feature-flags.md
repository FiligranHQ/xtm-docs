---
title: OpenCRQ feature flags
description: The feature flags of this version of OpenCRQ, what each hides and how to turn it on for
  development, generated from the source code.
sidebar_label: Feature flags
doc_type: reference
products:
  - opencrq
personas: [developer, platform-engineer]
generated: true
generator: reference:opencrq:feature-flags
---

::diagram{id=reference-opencrq-feature-flags}

A flag hides a feature that is still being built. Leave every flag off on a platform people use: what a flag hides can change or disappear from one version to the next.

When a flag leaves the registry, its feature ships to everyone, and a `FEATURE_FLAGS` that still names it stops the platform at boot. Remove the name before you upgrade. 0.261202.0 removes `enterprise-edition-status`: the **Filigran license** and **XTM One** cards it hid in :menu[Settings > Parameters] are part of every platform, and so is the **Go to details** link of the notice OpenCRQ shows when its registration with XTM One fails.
