---
title: 'Image analysis'
description: 'Review and explicitly submit visual evidence through an approved vision model.'
sidebar_position: 7
---

This guide describes the private-distribution edition. Its public GitHub source does not make it a public-catalog plugin. Keep its deployment and documentation separate from the public edition.

For images-only analysis, turn off **Include query data with images**. No query is required, even with empty-data behavior set to Block. Open **Images**, capture the dashboard or selected panels, or add PNG/JPEG files. Review the previews, choose **Use images**, then **Analyze images**. Administrator-approved vision support is required. Images are never submitted automatically.

Successful image analysis clears the pending attachment tray. The original submitted images remain in the frozen snapshot in memory for explicit follow-ups; those requests resend the original images without recapture or a data query. Clear analysis, a replacement assessment, navigation/unmount or model/provider changes discard the snapshot. Images are excluded from exports unless explicitly selected and are never saved with dashboards. PDF, CSV and office-file uploads are not supported.

Image evidence records the submitted captures/uploads, not a live view. Query/time/settings changes and newly prepared attachments can mark an assessment out of date, but the panel cannot detect every later visual change in other panels without another capture. Recapture and select **Analyze images** for a fresh visual assessment. **Analyze latest data** starts a fresh assessment using current data and any prepared attachments. It does not silently recapture dashboard images; prepare a new capture first for updated visual evidence.

Capture does not deliberately refresh queries, but scrolling can trigger initial lazy-panel queries and scheduled dashboard refreshes can still occur. Follow-ups reuse the original evidence; that does not prevent Grafana from independently refreshing the dashboard. Statistics require supplied query values and cannot establish exact values from image pixels.

## Image limits and review

Use PNG or JPEG files. The image limits are eight attachments, 4 MiB per image, 12 MiB combined, 4096 pixels per side, 16 million pixels per image, and 32 million pixels combined. Large images may be resized. The provider can impose smaller limits.

The secure companion must enable image analysis and approve the selected vision model. Inspect every preview, remove unwanted attachments, and confirm the provider is approved for the visible content. Metadata removal does not redact visible secrets. **Use images** closes preparation without running inference; **Analyze images** submits the images.

Use **Remove**, **Remove all images**, or **Clear analysis** to discard pending attachments. Clearing cannot retract content already sent to a provider.
