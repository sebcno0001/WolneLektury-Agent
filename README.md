# 📚 Wolne Lektury - Asystent AI

Inteligentny asystent AI do przeszukiwania i eksploracji katalogu polskiej literatury z [WolneLektury.pl](https://wolnelektury.pl), zbudowany przy użyciu PydanticAI i Gradio.

## 🎯 Opis projektu

Projekt to interaktywny asystent AI, który umożliwia użytkownikom łatwe wyszukiwanie książek, autorów i informacji literackich z bazy Wolnych Lektur. Agent korzysta z zaawansowanych modeli językowych (LLM) dostępnych przez Hugging Face, walidacji danych przez Pydantic oraz przyjaznego interfejsu użytkownika Gradio.

## ✨ Funkcje

- 🔍 **Wyszukiwanie książek** - szukaj po tytule, autorze, gatunku, epoce lub rodzaju literackim
- 📖 **Szczegóły książki** - pełne informacje o wybranej pozycji
- ✍️ **Informacje o autorach** - biografie i liczba dostępnych dzieł
- 📚 **Filtrowanie** - zaawansowane filtrowanie według wielu kryteriów
- 🌐 **Interfejs webowy** - prosty i intuicyjny interfejs Gradio
- ✅ **Walidacja danych** - wszystkie dane są walidowane przez modele Pydantic

## 🛠️ Technologie

- **PydanticAI** - framework do budowania agentów AI z walidacją typów
- **Hugging Face** - modele językowe (Kimi K2 Instruct, Qwen 2.5 7B)
- **Gradio** - interfejs użytkownika
- **Pydantic** - walidacja i serializacja danych
- **WolneLektury.pl API** - źródło danych o polskiej literaturze

## 📋 Wymagania

```
pydantic-ai
gradio
requests
transformers
pydantic
```

## 🚀 Instalacja

1. Sklonuj repozytorium:
```bash
git clone https://github.com/twoj-username/wolnelektury-asystent.git
cd wolnelektury-asystent
```

2. Zainstaluj wymagane pakiety:
```bash
pip install pydantic-ai gradio requests transformers pydantic
```

3. Skonfiguruj API key Hugging Face:
   - Zarejestruj się na [Hugging Face](https://huggingface.co/)
   - Wygeneruj API key
   - Zastąp wartość `api_key` w kodzie swoim kluczem

## 💻 Użycie

### Uruchomienie notebooka

Otwórz plik `PydanticAI-3.ipynb` w Jupyter Notebook lub VS Code i uruchom wszystkie komórki.

### Interfejs Gradio

Po uruchomieniu ostatniej komórki, interfejs Gradio zostanie uruchomiony i będzie dostępny lokalnie oraz przez link publiczny (share=True).

### Przykładowe zapytania

```
"Pokaż mi informacje o książce Lalka"
"Opowiedz o Adamie Mickiewiczu"
"Lista książek Bolesława Prusa"
"Jakie książki z epoki romantyzmu są dostępne?"
"Znajdź książki Henryka Sienkiewicza"
```

## 🔧 Architektura

### 1. API Integration Layer
Funkcje do komunikacji z API WolneLektury.pl:
- `fetch_api_data()` - uniwersalna funkcja do pobierania danych
- `search_books()` - wyszukiwanie książek
- `get_book_details()` - szczegóły książki
- `get_author_details()` - informacje o autorze
- `list_books()` - filtrowanie książek

### 2. Data Models (Pydantic)
Modele walidujące dane:
- `BookListItem` - pojedyncza pozycja w liście książek
- `BookList` - lista książek (max 10)
- `BookDetails` - szczegółowe informacje o książce
- `AuthorDetails` - informacje o autorze

### 3. AI Agent
Agent PydanticAI z:
- Modelami językowymi (Kimi K2 Instruct / Qwen 2.5 7B)
- Instrukcjami systemowymi w języku polskim
- Narzędziami (tools) do wyszukiwania
- Walidacją outputu przez modele Pydantic

### 4. User Interface
Interfejs Gradio z:
- Polem tekstowym do wprowadzania zapytań
- Sformatowaną odpowiedzią w Markdown
- Obsługą błędów i komunikatami dla użytkownika

## 📊 Walidacja danych

Wszystkie dane przechodzą przez walidację Pydantic:

- **Długość tekstu**: min/max dla wszystkich pól tekstowych
- **Format slug**: tylko małe litery, cyfry i myślniki
- **Zakres liczbowy**: 0-10 dla wyników, 0-1000 dla liczby książek autora
- **Pola opcjonalne**: opis i biografia mogą być puste
- **Typy danych**: ścisła kontrola typów (str, int, Optional)

## 🧪 Testy i porównanie modeli

Projekt zawiera testy porównawcze dwóch modeli AI:

| Model | Czas odpowiedzi | Typ wyniku | Ocena |
|-------|----------------|------------|-------|
| **Kimi K2 Instruct** | 9.09s | BookList | Wolniejszy, ogólny przegląd |
| **Qwen 2.5 7B** | 4.22s | BookDetails | Szybszy, pełne szczegóły |

**Wnioski**: Qwen 2.5 7B okazał się szybszy i bardziej precyzyjny w zwracaniu szczegółowych informacji o książkach.

## 📝 Przykładowe odpowiedzi

### Książka
```markdown
### 📖 Szczegóły książki

**Tytuł:** Lalka
**Autor:** Bolesław Prus
**Gatunek:** powieść
**Rodzaj:** epika
**Epoka:** pozytywizm
**Link:** [Zobacz książkę](https://wolnelektury.pl/katalog/lektura/lalka/)
```

### Autor
```markdown
### ✍️ Informacje o autorze

**Imię i nazwisko:** Adam Mickiewicz
**Liczba książek w katalogu:** 42
**Link:** [Strona autora](https://wolnelektury.pl/katalog/autor/adam-mickiewicz/)
```

## ⚠️ Ograniczenia

- Maksymalnie **10 wyników** na zapytanie (zapobiega przeciążeniu modelu)
- Wymaga **aktywnego API key** Hugging Face
- Agent odpowiada **tylko po polsku**
- Zależność od dostępności API WolneLektury.pl

## 🤝 Wkład

Projekt edukacyjny stworzony w ramach laboratorium ZTSI. Sugestie i pull requesty są mile widziane!

## 📄 Licencja

Projekt wykorzystuje dane z [WolneLektury.pl](https://wolnelektury.pl), które są dostępne na licencji Creative Commons.

## 🔗 Linki

- [WolneLektury.pl API](https://wolnelektury.pl/api/)
- [PydanticAI Documentation](https://ai.pydantic.dev/)
- [Gradio Documentation](https://www.gradio.app/docs/)
- [Hugging Face Models](https://huggingface.co/models)

---


