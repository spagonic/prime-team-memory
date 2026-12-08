# Architecture Decision Log (ADR)

## Indice

| ID | Data | Autore | Stato | Titolo |
|---|---|---|---|---|
| ADR-0001 | 2026-12-08 | Alice Win | Accepted | Use Miller-Rabin 40 rounds for prime generation |

---

### ADR-0001: Use Miller-Rabin 40 rounds for prime generation
- **Data**: 2026-12-08
- **Autore**: Alice Win
- **Stato**: Accepted
- **Contesto**: Need fast stdlib-only 128+ bit prime generation.
- **Decisione**: Use secrets + 40-round Miller-Rabin in src/primes.py.
- **Alternative scartate**: Trial division (too slow above 64-bit).
- **Conseguenze**: Sub-second 128/256-bit primes with <2^-80 error.
