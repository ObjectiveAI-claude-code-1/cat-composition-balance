# cat-composition-balance

## Overview

`cat-composition-balance` is a scalar function that evaluates the compositional quality of cat photography. Given a photograph containing a cat, it produces a score between 0 and 1 reflecting how purposeful, balanced, and visually resolved the cat's placement within the frame feels.

This function is not a rule-checker. It does not measure whether a cat falls on a rule-of-thirds gridline or sits at a golden-ratio intersection. Instead, it captures something more intuitive: does the photograph feel like someone meant it, or does it feel like an accident? A cat dead-center can score as highly as a cat at the edge of the frame — what matters is whether the specific placement in the specific photograph creates a feeling of intentional rightness.

## Input

The function accepts a single required field:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `photo` | `image` | Yes | A photograph containing a cat. |

The photograph may be any style — a professional studio portrait, a casual phone snapshot, a tightly cropped close-up, or a wide environmental shot. The cat may be the sole subject or share the frame with other elements such as furniture, landscapes, other animals, or people. The image may be in color or black and white, brightly lit or draped in shadow. What matters is that somewhere in the image there is a cat whose spatial relationship with the frame can be assessed.

## Output

A scalar score between **0** and **1**:

- **Scores near 1.0** indicate a photograph where the cat's placement feels fully intentional, the visual weight is distributed with purpose, and the cat and its surrounding space collaborate to form a unified composition.
- **Scores near 0.5** indicate a photograph where the composition is adequate but unremarkable — the placement isn't distractingly awkward, but it doesn't feel particularly deliberate or resolved either.
- **Scores near 0.0** indicate a photograph where the cat feels accidentally placed, the visual weight is distributed carelessly, and the space around the cat has no meaningful relationship with the subject.

The final score is the average of three sub-evaluations, each targeting a distinct dimension of compositional quality.

## What It Evaluates

The function evaluates three interconnected qualities. Each captures a different dimension of what makes a cat's placement within a photograph feel right.

### 1. Purposeful Placement

Does the cat's position within the frame feel deliberately chosen or accidental?

A well-placed cat feels anchored — as though the image was composed around it and would suffer if the cat were anywhere else. A poorly placed cat feels adrift: awkwardly bisected by the frame's edge, stranded in a no-man's-land between center and margin, or crammed into a corner as an afterthought.

No position is inherently better than another. Centered, off-center, small and distant — any placement can feel purposeful if the composition commits to that choice. The evaluation asks whether the viewer would feel the urge to mentally nudge the cat in any direction. If not, the placement is working.

### 2. Visual Equilibrium

Is the visual weight distributed across the image in a way that feels balanced and resolved?

Every element in a photograph carries visual weight: the cat, surrounding objects, areas of brightness and darkness, regions of texture and emptiness. Visual equilibrium is achieved when these weights are distributed intentionally — whether through symmetry, asymmetric counterbalance, or deliberate tension that serves the image's mood.

The evaluation penalizes the feeling of visual unease from carelessly distributed weight: a heavy subject in one corner with nothing anchoring the rest of the frame, a bright distraction pulling the eye away without justification, or the sense that the image is tipping over without anyone having intended it.

### 3. Spatial Harmony

Do the cat and the space surrounding it feel like they are in conversation with each other?

This evaluation examines whether the space around the cat feels considered and meaningful rather than leftover. A tightly cropped portrait should feel intimate and precise, not claustrophobic. A wide shot should contextualize the cat within a world, not strand it in a purposeless void. The direction the cat faces or gazes matters — a cat looking to one side should have space in that direction for the gaze to travel into.

When spatial harmony is present, the entire rectangle of the image feels unified. The cat and the space are not competing or ignoring each other — they are collaborating to create a single, coherent visual statement.

## Use Cases

- **Photo culling**: A photographer sorting through hundreds of shots from a session can use the score to quickly surface the frames where the cat's placement feels most compositionally resolved.
- **Social media curation**: Platforms can help users select their most visually compelling cat photos, or curate featured galleries that feel polished rather than haphazard.
- **Photography education**: Aspiring photographers can study their scores over time to develop compositional intuition, noticing which placements score well and beginning to internalize why.
- **Stock photo libraries**: Large image collections can be organized and ranked by compositional quality, surfacing the strongest images for buyers.
- **Animal shelter listings**: Well-composed adoption photos meaningfully increase an animal's chance of finding a home. The function can help shelters identify or prioritize their most effective images at scale.
- **Automated quality gates**: Any pipeline processing cat imagery can use the score as a compositional quality filter, ensuring only visually resolved images pass through.

## Philosophy

Composition is not a formula. This function does not reward adherence to classical rules or punish deviation from them. It perceives whether the specific placement of a specific cat in a specific photograph produces a sense of intentional rightness — the quiet visual certainty that separates a photograph that feels inevitable from one that feels like an accident.