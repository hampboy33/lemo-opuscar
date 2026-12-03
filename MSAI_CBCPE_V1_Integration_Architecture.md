# M.S.A.I. Code-Based Cinematic Production Engine (CBCPE) V1

## Integration Architecture for Lemo-Opuscar

**Status:** Architecture baseline\
**Target repository:** `hampboy33/lemo-opuscar`\
**Target branch:** `msai/cbcpe-v1-integration`\
**Integration principle:** M.S.A.I. owns creative intent and
orchestration; Lemo-Opuscar remains an independently maintained
code-based rendering engine.

------------------------------------------------------------------------

## 1. Mission

CBCPE adds a code-rendered filmmaking pathway to the M.S.A.I. filmmaking
brain. It does not replace AI-video generation, conventional editing, or
the existing V13 Cinematic Video Generation System.

CBCPE is responsible for projects whose visual language can be built
efficiently and repeatably with deterministic 2D, WebGL, Three.js,
procedural animation, typography, data visualization, diagrams,
miniature scenes, and other code-authored techniques.

The integration must preserve the upstream engine's renderer, style
definitions, production tools, and update path. M.S.A.I.-specific
behavior belongs in a separate adapter/orchestration layer.

## 2. System boundaries

### M.S.A.I. owns

-   Story intent, screenplay interpretation, dramatic structure, shot
    purpose, and audience experience.
-   Production-method selection and hybrid-production planning.
-   Character, location, prop, continuity, and visual reference
    specifications.
-   The Three-Layer Realism Engine and its evaluation criteria.
-   Dialogue and vocal-performance specifications.
-   Cross-engine continuity, delivery requirements, and final quality
    review.

### Lemo-Opuscar owns

-   Its style library and style-specific invariants.
-   Code-based frame construction and rendering.
-   Existing sound, voice, subtitle, mixing, and render utilities.
-   Existing technical contracts and style-specific production guidance.
-   Its own release/update lifecycle and upstream attribution.

### Adapter owns

-   Translating M.S.A.I. production intent into a Lemo-compatible
    project brief.
-   Validating required project inputs and renderer constraints.
-   Mapping shots and timed beats to code-rendered scenes.
-   Returning render artifacts, timing metadata, warnings, and
    validation results to M.S.A.I.
-   Keeping all M.S.A.I.-specific extensions outside upstream-owned core
    and style files.

## 3. Production routing

The brain evaluates each sequence, not merely the entire film, and
selects one of three routes:

1.  **Code-native:** Use CBCPE for graphic, illustrative, diagrammatic,
    data-driven, procedural, stylized, or repeatable animation.
2.  **AI-video-native:** Use V13 when the shot depends on photorealistic
    live-action behavior, nuanced human acting, naturalistic physical
    interaction, or generative cinematic imagery.
3.  **Hybrid:** Combine code-rendered titles, maps, interfaces,
    diagrams, transitions, overlays, and compositing elements with
    AI-generated or photographed footage.

Routing is based on shot requirements, realism demands, controllability,
production cost, rights, and delivery format. Never select code
rendering merely because it is available.

### Routing decision record

For every sequence, record: - `sequence_id` - `preferred_route`:
`code | ai_video | hybrid` - `reason` - `required_realism` -
`required_assets` - `duration_seconds` - `aspect_ratio` - `frame_rate` -
`audio_requirements` - `continuity_dependencies` - `fallback_route`

## 4. M.S.A.I. production contract

The adapter accepts a normalized production brief. This is a conceptual
schema; implementations may use JSON, YAML, or typed application
objects.

``` json
{
  "project": {
    "id": "project-id",
    "title": "Project title",
    "language": "en",
    "duration_seconds": 60,
    "delivery": {
      "width": 1920,
      "height": 1080,
      "fps": 24
    }
  },
  "creative_intent": {
    "logline": "One-sentence story intent",
    "tone": ["tense", "restrained"],
    "audience_effect": "What the viewer should feel or understand"
  },
  "sequence": {
    "id": "seq-001",
    "route": "code",
    "style_id": "style-slug",
    "duration_seconds": 12,
    "shots": []
  },
  "realism_profile": {
    "visual": "stylized",
    "behavioral": "not_applicable_or_reference_driven",
    "performance": "voice_or_character_specific"
  },
  "audio": {
    "dialogue": [],
    "ambience": [],
    "foley": [],
    "music": [],
    "mix_target_lufs": -14
  },
  "assets": {
    "owned_or_cleared": [],
    "reference_only": [],
    "restricted_or_excluded": []
  }
}
```

Do not pass an M.S.A.I. brief directly into the renderer without an
adapter validation step. The adapter must resolve unsupported features,
missing assets, incompatible aspect ratios, style prerequisites, and
runtime dependencies before rendering.

## 5. Three-Layer Realism integration

The Three-Layer Realism Engine remains a centrally orchestrated M.S.A.I.
department. It is not replaced by Lemo's visual style checks.

### Layer A: Visual realism

Evaluate appearance, anatomy where relevant, materials, lighting logic,
spatial consistency, detail hierarchy, perspective, scale, and
legibility.

For code-native stylization, evaluate internal consistency with the
chosen medium rather than demanding photorealism.

### Layer B: Behavioral realism

Evaluate movement, gestures, gaze, breathing, timing, physical
reactions, object handling, weight, anticipation, follow-through, and
environmental interaction.

For non-human or diagrammatic subjects, translate this layer into motion
causality and physically coherent transitions where applicable.

### Layer C: Performance realism

Evaluate psychological authenticity, emotional continuity, vocal
intention, dialogue rhythm, subtext, pauses, emphasis, and reactive
listening.

For dialogue-bearing characters, every spoken line must carry its
vocal-performance direction directly in the line specification: speaker,
tone, delivery, pace, emotional intention, emphasis, and pauses. A
separate general acting note does not replace line-level direction.

### Gate behavior

-   `PASS`: continue.
-   `PASS_WITH_NOTES`: continue and preserve warnings in the delivery
    report.
-   `REVISE`: revise the affected shot or audio segment.
-   `ROUTE_CHANGE`: send the sequence to AI-video or hybrid production
    if code-native production cannot meet the realism requirement.

A stylized look is not permission for weak staging, meaningless motion,
incoherent sound, or emotionally empty performance.

## 6. Production workflow

1.  **Intake:** Parse the approved story or brief. Do not rewrite the
    approved screenplay without authorization.
2.  **Breakdown:** Identify sequences, shots, dialogue, characters,
    locations, props, transitions, and continuity requirements.
3.  **Routing:** Assign code, AI-video, or hybrid production at
    sequence/shot level.
4.  **Style mapping:** Select a compatible Lemo style only for
    code-routed shots. Preserve style invariants.
5.  **Treatment:** Define the sequence structure, shot plan, timing,
    sound plan, and visual grammar before implementation.
6.  **Asset and rights check:** Verify ownership, licences, provenance,
    and external-service disclosure requirements.
7.  **Build:** Generate the code-rendered project in a user project
    directory. Do not modify upstream `core/` or `styles/` for an
    individual film.
8.  **Render:** Produce stills, frame sequences, audio, subtitles, and
    final media using the supported tools.
9.  **Technical QA:** Check page readiness, deterministic rendering,
    frame errors, text reading time, subtitle sync, audio levels,
    missing assets, and output integrity.
10. **Realism QA:** Run the Three-Layer Realism checks and route-change
    logic.
11. **Editorial QA:** Review pacing, shot purpose, continuity, sound
    transitions, emotional arc, and ending.
12. **Delivery:** Return final media, source project, build
    instructions, subtitles where applicable, treatment, credits, and a
    QA report.

## 7. Quality gates

### Technical

-   No blank, corrupt, NaN, or missing frames.
-   Deterministic frame rendering for the same inputs and seed.
-   Correct dimensions, frame rate, duration, and encoding.
-   Text remains readable for its intended duration and is not obscured.
-   Dialogue and subtitles are synchronized.
-   Audio mix meets the project target; default target may be -14 LUFS
    where appropriate.
-   Build script reproduces the output from documented dependencies.

### Creative

-   The opening establishes a clear hook.
-   Every shot has a story, information, or emotional purpose.
-   Motion has anticipation, action, and follow-through where relevant.
-   Sound is designed in ambience, foley, and music layers.
-   Pacing varies intentionally.
-   The ending resolves, reframes, or deliberately echoes the opening.
-   No demo story, character, distinctive shot, logo, or protected
    expression is copied.

### M.S.A.I. realism

-   Visual, behavioral, and performance realism are assessed
    independently.
-   A style-specific technical pass cannot substitute for a realism
    pass.
-   Known limitations and unresolved failures are disclosed rather than
    silently accepted.

## 8. Licensing, provenance, and updates

-   Keep upstream Lemo-Opuscar files intact unless a change is required
    and permitted under the applicable licence.
-   Keep M.S.A.I. adapter code, schemas, orchestration, and integration
    documentation in clearly separate paths.
-   Preserve required notices and attribution for upstream code and any
    retained third-party assets.
-   Do not copy or redistribute upstream documentation or style prompts
    into a commercial M.S.A.I. product without confirming the applicable
    permissions.
-   Track the exact upstream version or commit used by each production.
-   Maintain a compatibility record when upstream updates change
    renderer contracts, style metadata, dependencies, or quality checks.
-   Keep generated project assets, source, credits, and user-provided
    materials in the project directory, not in upstream style folders.

## 9. Suggested repository layout

``` text
msai/
  cbcpe/
    README.md
    ARCHITECTURE.md
    schemas/
      production-brief.schema.json
      render-result.schema.json
      qa-report.schema.json
    adapter/
      brief-normalizer.*
      style-capability-registry.*
      project-builder.*
      render-runner.*
      result-collector.*
    routing/
      route-selector.*
      hybrid-compositor-contract.md
    realism/
      visual-gate.md
      behavioral-gate.md
      performance-gate.md
    qa/
      technical-checklist.md
      creative-checklist.md
    tests/
      fixtures/
      contract-tests/
```

The proposed layout is additive. Do not create empty placeholder modules
and call them an implementation. Each module must have executable
behavior and tests before it is marked complete.

## 10. Milestones

### M1 --- Architecture and compatibility baseline

-   Confirm repository ownership, default branch, upstream relationship,
    and current commit.
-   Freeze the adapter boundary and production contract.
-   Record upstream licence and attribution requirements.
-   Document route-selection rules and realism gates.

**Acceptance:** architecture reviewed; no upstream core files modified.

### M2 --- Read-only capability registry

-   Parse available style metadata and declared prerequisites.
-   Build a machine-readable registry of styles, categories,
    aspect/frame-rate constraints, image-generation requirements, and
    rendering capabilities.
-   Detect missing runtime dependencies without installing them
    automatically.

**Acceptance:** registry matches the checked-out library and reports
unsupported requirements clearly.

### M3 --- Brief adapter and project scaffolder

-   Convert approved M.S.A.I. briefs into a validated Lemo project plan.
-   Create project-local files only.
-   Preserve shot IDs, timing, dialogue direction, continuity metadata,
    and asset provenance.

**Acceptance:** fixture briefs produce valid project plans and do not
mutate upstream files.

### M4 --- Render bridge

-   Invoke the supported rendering commands.
-   Capture logs, exit codes, artifacts, and metadata.
-   Handle timeouts and failures without leaving partial outputs.

**Acceptance:** a small known-good fixture renders and its output is
verified.

### M5 --- Three-Layer Realism and QA bridge

-   Run technical checks and M.S.A.I. realism gates.
-   Return actionable shot-level failures.
-   Support `REVISE` and `ROUTE_CHANGE` outcomes.

**Acceptance:** seeded test cases trigger the correct gate outcomes.

### M6 --- Hybrid production bridge

-   Define interfaces for code-generated overlays, titles, diagrams,
    transitions, and compositing assets alongside V13 footage.
-   Preserve timing, color, alpha, aspect ratio, and audio
    synchronization.

**Acceptance:** a test sequence combines code-rendered and external
footage assets without timing drift.

### M7 --- Production pilot

-   Complete one short project from approved brief through final render.
-   Review output, source reproducibility, credits, and QA report.
-   Document limitations before general release.

**Acceptance:** one reproducible pilot passes all required gates.

## 11. Non-goals

CBCPE V1 does not: - Replace V13 or claim to generate photorealistic
live-action footage. - Rewrite approved scripts autonomously. - Copy
upstream documentation wholesale into M.S.A.I. - Automatically install
system dependencies without user authorization. - Treat style count as a
quality score. - Claim production readiness before a real render and QA
test pass.

## 12. Current implementation status

This document defines the architecture baseline only. It does not claim
that an adapter, renderer bridge, capability registry, or hybrid
compositor has already been implemented. Those are subsequent
engineering milestones and must be validated with executable tests.
