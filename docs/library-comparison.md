# Confronto con le principali librerie TUI Python

Questo documento confronta uTUI con alcune delle principali librerie Python per interfacce
terminali e output semigrafico. Il confronto e' aggiornato al 29 luglio 2026.

Questi progetti non appartengono tutti alla stessa categoria: Textual e Urwid sono framework
applicativi, prompt_toolkit e' specializzato nell'input interattivo, Rich nel rendering, mentre
uTUI vuole essere un micro-renderer incorporabile.

Legenda: supporto nativo = **si**; supporto parziale o demandato all'applicazione = **parziale**;
funzionalita' non prevista = **no**.

## Confronto funzionale

| Libreria | Modello | Widget e layout | Input/event loop | Mouse | Scroll/modal | Async/animazioni | Dipendenze runtime | ASCII e no-color |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [uTUI](https://github.com/TheBitPoets/utui) | Renderer puro: produce righe o stringhe e non stampa | Set compatto: pannelli, righe, colonne, liste, scroll e modal | Parziale: primitive input e resize; loop e stato restano all'applicazione | No | Si, con stato controllato dal chiamante | No | **Nessuna** | Si: contratto ASCII completo e ANSI opzionale |
| [Urwid](https://urwid.org/manual/overview.html) | Toolkit TUI tradizionale basato su widget e canvas | Molto ricco: form, liste lazy, pile, colonne e overlay | Si: `MainLoop` e adapter asyncio, Twisted, GLib, Trio e altri | Si | Si | Async si; animazioni non centrali | `wcwidth`, `typing-extensions`; extra opzionali | Parziale: ASCII costruibile dall'applicazione; Unicode e colori avanzati |
| [asciimatics](https://asciimatics.readthedocs.io/en/stable/intro.html) | Motore terminale orientato a scene, effetti e animazioni | Form, frame, dialoghi, layout e popup | Si: `Screen.play()`, scene ed eventi | Si | Si | Animazioni si; async soprattutto cooperativo | `pyfiglet`, Pillow, `wcwidth`; `pywin32` su Windows | Parziale: adatto all'ASCII art, ma senza il contratto minimale di uTUI |
| [PyTermGUI](https://github.com/bczsalba/pytermgui) | Framework TUI desktop-like con window manager | Ricco: form, finestre, splitter, modali e temi | Si: manager, compositor e callback | Si, avanzato | Si | Thread di redraw e animazioni | `wcwidth`, `typing_extensions`; YAML opzionale | Si: `NO_COLOR` e preset ASCII |
| [cur_tools](https://github.com/pabloniklas/cur_tools) | Raccolta procedurale di strumenti `curses` | Menu, popup, form, editor e file browser; coordinate manuali | Loop bloccanti incorporati nelle funzioni | No | Parziale: implementazioni specifiche | No | Standard library su Unix; `windows-curses` su Windows | Parziale: stile retro/curses, senza garanzia formale di output stabile |
| [Textual](https://github.com/Textualize/textual) | Framework applicativo completo e reattivo | Molto ricco: tabelle, tree, form, tab, Markdown, screen e CSS | Si: message pump ed event loop asyncio | Si | Si | Async e animazioni si | Diverse, tra cui Rich e markdown-it-py | Parziale: Unicode-first; nessun fallback ASCII globale |
| [prompt_toolkit](https://python-prompt-toolkit.readthedocs.io/en/3.0.52/) | Toolkit per prompt, REPL e applicazioni full-screen | Split, finestre, dialoghi, buffer e controlli | Eccellente: completion, history, Vi/Emacs e key binding | Parziale | Si | Async si | `wcwidth` | Parziale: ottimo Unicode; nessun contratto ASCII globale |
| [Rich](https://github.com/Textualize/rich) | Renderer e formatter, non framework TUI interattivo | Tabelle, panel, tree, Markdown, syntax, progress e layout | No, salvo il semplice `Console.input()` | No | No: offre Layout e Live, ma non focus o modal | Parziale: aggiornamenti `Live` | Pygments e markdown-it-py | Parziale: `NO_COLOR` e box ASCII selezionabili, non fallback globale |

Per approfondire, consultare anche la documentazione ufficiale relativa a
[widget e layout Urwid](https://urwid.org/manual/widgets.html),
[widget asciimatics](https://asciimatics.readthedocs.io/en/stable/widgets.html),
[widget Textual](https://textual.textualize.io/widgets/),
[layout prompt_toolkit](https://python-prompt-toolkit.readthedocs.io/en/3.0.52/pages/reference.html)
e [Layout e Live di Rich](https://rich.readthedocs.io/en/latest/layout.html).

## Perche' scegliere uTUI

Il vantaggio di uTUI non e' una maggiore completezza. La libreria offre invece un contratto molto
piu' piccolo e prevedibile.

uTUI e' interessante quando servono contemporaneamente:

- zero dipendenze runtime;
- output ASCII garantito e ANSI realmente opzionale;
- rendering puro e deterministico;
- nessuna stampa o logica applicativa nei widget;
- controllo dell'event loop lasciato all'applicazione;
- integrazione progressiva in una CLI gia' esistente;
- layout responsive senza adottare un framework completo;
- snapshot test esatti a diverse dimensioni;
- comportamento coerente su Windows, Linux, CI e ambienti headless;
- API pubblica piccola, leggibile e piu' facile da mantenere stabile.

La differenza architetturale fondamentale e':

```text
Textual / Urwid / PyTermGUI
applicazione dentro il framework

uTUI
applicazione esistente -> widget -> frame ASCII -> terminale scelto dall'applicazione
```

Questo modello ha permesso l'integrazione con `scripts/student_lab_layout.py` senza spostare
responsabilita' applicative nella libreria: la TUI studente continua a possedere dizionari,
layout persistente, comandi, input e ridisegno, usando uTUI solamente per trasformare quello stato
in un frame stabile.

## Use case adatti a uTUI

- Dashboard read-mostly con stato di workspace, test, grading e runner.
- Pannelli di dettaglio, report, guide rapide e richieste di aiuto.
- Strumenti didattici distribuiti su computer non omogenei.
- CLI amministrative che devono funzionare senza installare dipendenze.
- Ambienti offline, air-gapped, container minimali o macchine di laboratorio.
- Output semigrafico da verificare tramite snapshot test.
- Migrazione incrementale di una CLI esistente verso una TUI.
- Applicazioni che hanno gia' un proprio loop, modello dati o sistema di comandi.
- Rendering riutilizzato in terminale, test, documentazione o file di testo.

## Quando scegliere le alternative

| Esigenza principale | Scelta piu' adatta |
| --- | --- |
| Applicazione ricca, moderna, reattiva, con CSS e mouse | **Textual** |
| Toolkit TUI tradizionale maturo, liste grandi e integrazioni async | **Urwid** |
| Animazioni, sprite, effetti e ASCII art | **asciimatics** |
| REPL, shell, debugger, completion e editing Vi/Emacs | **prompt_toolkit** |
| Tabelle, log, progress bar e output CLI elegante | **Rich** |
| Finestre desktop-like, drag, hover e mouse avanzato | **PyTermGUI** |
| Piccolo programma retro gia' basato su curses | **cur_tools** |
| Renderer ASCII puro, minimale e incorporabile | **uTUI** |

La README di PyTermGUI segnala che lo sviluppo principale si sta spostando verso Shade 40.
`cur_tools`, invece, e' un progetto molto piu' piccolo e non rappresenta un framework generale
direttamente comparabile.

In sintesi, uTUI e' la scelta appropriata quando semplicita', controllo, portabilita' e
determinismo valgono piu' dell'ampiezza funzionale. Per editor avanzati, mouse, form complessi,
command palette, animazioni o applicazioni async estese, conviene scegliere una delle librerie
piu' complete.
