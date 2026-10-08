# Windows Blue Team Toolkit

Zestaw narzędzi do wykrywania, analizy i usuwania zagrożeń w środowisku Windows — monitorowanie procesów, analiza pamięci operacyjnej, threat hunting oraz reagowanie na incydenty (incident response).

Narzędzia opierają się na podejściu Purple Team: wykorzystaniu znajomości mechanizmów defensywnych oraz specyfiki systemów Windows (memory dumping, zawieszanie procesów, wgląd na poziomie jądra) w celu skutecznej obrony i analizy.

> Narzędzia przeznaczone do celów edukacyjnych oraz autoryzowanej analizy w izolowanym środowisku laboratoryjnym.

---

## Komponenty zestawu

### SnitchHunter — Real-Time Process Monitor
Monitoruje uruchamianie nowych procesów w czasie rzeczywistym. Rejestruje nazwę procesu, PID, parent PID (PPID) oraz pełną ścieżkę wykonywalną. Służy do wyłapywania nieautoryzowanej lub ukrytej aktywności (MITRE ATT&CK T1057).

### Exorcist — Persistence Remover
Identyfikuje i neutralizuje typowe mechanizmy utrzymania dostępu (persistence): niestandardowe wywołania `dllhost.exe`, obiekty WMI (Event Subscriptions), złośliwe zadania w Harmonogramie Zadań (Scheduled Tasks) oraz wpisy w rejestrze (`Run`/`RunOnce`) wskazujące na katalogi użytkownika (`AppData`/`Temp`).

### dllhost_watchdog — COM Surrogate Monitor
Śledzi aktywność procesu `dllhost.exe` (COM Surrogate), zamraża podejrzane instancje i wykonuje zrzut pamięci (memory dump) do dalszej analizy śledczej.

### GhostTrap — Suspend & Dump Framework
Dwuetapowy framework: komponent w C++ zawiesza procesy spoza zdefiniowanej białej listy, a moduł PowerShell wykonuje zrzut ich pamięci operacyjnej. Służy do przechwytywania krótko żyjących procesów.

### win-kernel-visibility-manager — Kernel Visibility Framework
Szkielet sterownika trybu jądra (Kernel-mode) demonstrujący techniki analizy procesów i wykrywania ukrytych struktur w systemie (cross-view detection).

### audit_domowy — Network Audit Scanner
Skaner sieciowy LAN realizujący wykrywanie aktywnych hostów, skanowanie portów i usług, identyfikację producentów na podstawie adresów MAC oraz wstępną ocenę podatności.

---

## Podstawa architektoniczna

Projekt opiera się na integracji technik analitycznych z mechanizmami obronnymi. Narzędzia wykorzystują niskopoziomowe funkcje systemu Windows do analizy zachowania procesów, inspekcji pamięci oraz weryfikacji ciągłości operacyjnej środowiska.

---

## Status i roadmapa

- [x] SnitchHunter — wersja stabilna
- [x] Exorcist — wersja stabilna (optymalizacja detekcji i refaktoryzacja)
- [x] dllhost_watchdog / GhostTrap — wersje stabilne (analiza pamięci)
- [x] audit_domowy — wersja stabilna
- [x] win-kernel-visibility-manager — szkielet edukacyjny i struktura detekcji
- [ ] Ujednolicenie formatu logowania zdarzeń
- [ ] Integracja z mechanizmem weryfikacji podpisów cyfrowych (redukcja FP)
- [ ] Eksport zdarzeń do formatów zgodnych z systemami SIEM

---

## Autor

**Adrian Jędrocha** (`salmontts`)  
*Cybersecurity Researcher & Developer*  
GitHub: [github.com/salmontts](https://github.com/salmontts)

## Licencja

MIT
