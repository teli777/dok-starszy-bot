# Starszy bot Gravis


## Opis i zakres

Dokumentacja starszego bota Telegram w Pythonie, kierującego rozmowy do modeli AI, n8n lub Hermesa; projekt zastąpiony.

### Główne funkcje

- Kierowanie rozmów do modelu.
- integracja z n8n, lokalnym AI lub Hermesem.
- przechowywanie stanu..

### Jak działa

```mermaid
flowchart LR
    N0["Wiadomość Telegram"] --> N1
    N1["starszy bot"] --> N2
    N2["wybrana usługa"] --> N3
    N3["odpowiedź"]
```

[Schemat w docs/img](docs/img/przeplyw.md). To schemat, nie zrzut działającej aplikacji.

### Technologie

Python, Telegram, SQLite i Docker Compose.

### Status i ograniczenia

Projekt historyczny, zastąpiony w dokumentacji przez codex-telegram. Starszy kontener ma pozostać zatrzymany; nie uruchamiano go.

Opis uzupełniono 9 grudnia 2026 na podstawie istniejącego README i dokumentacji projektowej z 2–3 grudnia. Nie jest to nowy test produkcyjny.
