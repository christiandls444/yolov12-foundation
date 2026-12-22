---
name: audit-dataset
description: Guide the student through checking a computer vision dataset. Use when they ask whether a dataset, its labels, masks, splits, or duplicates are correct, or how to describe its limitations.
---

# Audit the dataset

Read `topic/topic.md` first. If the student asked about one item, start there. Otherwise cover these one at a time:

1. **Source:** link, license, citation, and version.
2. **Counts:** images, labels, and classes in each split.
3. **Pairs:** missing, empty, or damaged images and labels.
4. **Labels:** format, class names, and samples drawn on top of the image.
5. **Leakage:** exact duplicates, similar images, and the same person or scene in several splits.
6. **Limits:** missing groups, imbalance, image quality, and unclear labels.

You may run read-only checks to help find a problem. Keep any script outside the repo, tell the student it must not be submitted, and explain how they can make the same check themselves. Ask before downloading a dataset.

Report each item as checked, problem found, or not checked. Never fill in numbers from memory.
