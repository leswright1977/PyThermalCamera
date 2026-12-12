# ADR 0001: Python-first implementation with a staged Rust evaluation

- **Status:** Accepted
- **Date:** 2026-12-12

## Context

The project communicates with a Topdon TC001 thermal camera and processes and displays its image stream. The immediate priority is to get a reliable, usable proof of concept running, including on the Steam Deck. The existing implementation is written in Python and uses OpenCV for image processing.

Rust may offer benefits for a later production-oriented implementation, including compile-time safety, predictable performance, concurrency, and simpler distribution as a compiled application. However, a full rewrite before the camera pipeline and user-facing behaviour are proven would add risk and slow iteration.

## Decision

Develop and validate the initial system in **Python**, retaining **OpenCV** for image processing.

After the Python proof of concept is working reliably and the system's requirements and behaviour are understood, evaluate a **staged migration to Rust**. This is a planned future evaluation, not a commitment to rewrite the entire application immediately.

If Rust is adopted, prefer an incremental approach:
1. Identify and measure the components that would benefit most from Rust.
2. Port one bounded component at a time, keeping the working Python application usable.
3. Initially retain OpenCV through suitable Rust bindings where practical, rather than replacing the language and image-processing stack simultaneously.
4. Validate camera communication, frame decoding, temperature calculations, overlays, display orientation, recording, and Steam Deck compatibility after each stage.
5. Consider replacing OpenCV only if there is a demonstrated technical or maintenance benefit.

## Rationale

- Python enables faster experimentation while the hardware integration and proof of concept are still evolving.
- OpenCV already provides the image-processing functionality used by the current application.
- Deferring a rewrite avoids introducing multiple sources of change before the system is understood.
- A staged Rust evaluation preserves the option to improve reliability, deployment, concurrency, or performance later, based on evidence rather than assumptions.

## Consequences

- The initial implementation and proof of concept remain in Python with OpenCV.
- The project should keep module boundaries and interfaces clear enough to make future component-by-component migration feasible.
- Rust adoption should be driven by measured needs and a stable understanding of the system, not undertaken solely for the sake of changing languages.
- The Rust evaluation begins only after the Python system is running properly and the proof of concept has been demonstrated.
